# База знаний: Battle for Wesnoth - Ценные паттерны и решения

> Исследование кодовой базы Battle for Wesnoth для извлечения универсальных паттернов, применимых в разработке пошаговых стратегий, особенно для C# и Godot.

---

## 1. Candidate Action System (RCA) - Система оценки действий для AI

**Файлы:** `src/ai/composite/rca.hpp`, `src/ai/composite/goal.hpp`

**Категория:** ⭐⭐⭐ Действительно ценная находка

### Описание

Элегантная система для организации AI в пошаговых играх, основанная на оценке и выборе действий (кандидатов).

### Ключевые компоненты

#### Candidate Action
```cpp
class candidate_action {
    virtual double evaluate() = 0;  // Оценка действия, возвращает score
    virtual void execute() = 0;     // Выполнение действия

    bool is_enabled() const;
    double get_score() const;
    double get_max_score() const;

    static const double BAD_SCORE;   // <= 0, действие не будет выбрано
    static const double HIGH_SCORE;  // Очень высокий приоритет
};
```

#### Goal System
- **target_unit_goal** - цель на конкретном юните с приоритетом
- **target_location_goal** - цель на локации с terrain filter
- **protect_goal** - защита цели с радиусом действия
- **lua_goal** - скриптуемые цели через Lua

### Преимущества паттерна

1. **Модульность** - каждое действие инкапсулировано
2. **Приоритизация** - система score позволяет AI выбирать лучшие действия
3. **Композиция** - легко добавлять новые типы действий
4. **Тестируемость** - каждое действие можно тестировать отдельно
5. **Расширяемость** - Factory pattern для создания действий

### Адаптация для C#/Godot

```csharp
public interface ICandidateAction
{
    double Evaluate();
    void Execute();
    bool IsEnabled { get; set; }
    double Score { get; }
}

public class AttackCandidateAction : ICandidateAction
{
    private readonly Unit _unit;
    private readonly Vector2I _target;

    public double Evaluate()
    {
        if (!CanAttack()) return CandidateAction.BAD_SCORE;

        // Оценка на основе:
        // - Урона
        // - Шанса победы
        // - Стратегической ценности цели
        return CalculateScore();
    }

    public void Execute()
    {
        // Выполнить атаку
    }
}

public class AIController
{
    private List<ICandidateAction> _actions = new();

    public void PerformTurn()
    {
        // Оценить все действия
        foreach (var action in _actions.Where(a => a.IsEnabled))
        {
            action.Evaluate();
        }

        // Выбрать лучшее
        var best = _actions.OrderByDescending(a => a.Score).FirstOrDefault();
        best?.Execute();
    }
}
```

### Применимость

- ✅ Пошаговые стратегии
- ✅ Тактические RPG
- ✅ Любые игры с AI, принимающим решения на основе оценки вариантов
- ✅ Системы планирования действий (GOAP-подобные)

---

## 2. Power Projection - Метрика оценки силы позиции

**Файлы:** `src/ai/contexts.cpp:972-1051`

**Категория:** ⭐⭐⭐ Действительно ценная находка

### Описание

Универсальная метрика для оценки "силы" или "угрозы" позиции на карте. AI использует её для оценки опасности позиций и принятия тактических решений.

### Формула

```cpp
double power_projection(const map_location& loc, const move_map& dstsrc) {
    // Для каждого юнита, способного достичь соседних клеток:

    // 1. HP фактор (квадратный корень для уменьшения эффекта ранений)
    int64_t hp = sqrt(unit.hitpoints / unit.max_hitpoints) * 1000;

    // 2. Урон от самой сильной атаки с учетом времени суток
    int64_t most_damage = max_attack_damage * (100 + tod_modifier);

    // 3. Defense на местности
    int64_t defense = 100 - unit.defense_modifier(terrain);

    // 4. Бонус за деревню (x3 vs x2)
    int64_t village_bonus = is_village ? 3 : 2;

    // Итоговая формула
    rating = (hp * defense * most_damage * village_bonus) / 200;

    return sum_of_all_units_ratings;
}
```

### Ключевые особенности

1. **Учет раненых юнитов** - sqrt() делает раненых юнитов менее слабыми
2. **ToD модификаторы** - lawful/chaotic/liminal выравнивания
3. **Местность важна** - defense modifier влияет на оценку
4. **Деревни ценнее** - 1.5x бонус для деревень
5. **Итеративная оптимизация** - находит лучшие позиции для каждого юнита

### Применение в AI

```cpp
// Оценка опасности позиции
const double vulnerability = power_projection(loc, enemy_dstsrc);
const double support = power_projection(loc, friendly_dstsrc);

// Принятие решения
if (vulnerability > unit.hitpoints && vulnerability > support) {
    // Позиция слишком опасна - отступить
}

// Оценка лучшей защитной позиции
defensive_position best_pos = find_best_defensive_position(
    [](const map_location& loc) {
        return power_projection(loc, dstsrc) / power_projection(loc, enemy_dstsrc);
    }
);
```

### Адаптация для C#/Godot

```csharp
public class TacticalEvaluator
{
    public double PowerProjection(Vector2I location, Dictionary<Vector2I, List<Unit>> moveMap)
    {
        double totalPower = 0;

        foreach (var adjacentHex in GetAdjacentHexes(location))
        {
            if (!moveMap.TryGetValue(adjacentHex, out var units)) continue;

            foreach (var unit in units)
            {
                // HP фактор
                double hpFactor = Math.Sqrt(unit.HP / (double)unit.MaxHP);

                // Лучшая атака
                int mostDamage = unit.Attacks.Max(a => a.Damage * a.NumStrikes);

                // Защита на местности
                int defense = 100 - unit.GetDefenseModifier(GetTerrain(adjacentHex));

                // Бонус деревни
                int villageBonus = IsVillage(adjacentHex) ? 3 : 2;

                // Итоговый рейтинг
                double rating = (hpFactor * 1000 * defense * mostDamage * villageBonus) / 200.0;
                totalPower += rating;
            }
        }

        return totalPower;
    }

    // Найти безопасную позицию для юнита
    public Vector2I FindSafePosition(Unit unit, List<Vector2I> candidates)
    {
        return candidates
            .OrderByDescending(pos => {
                double support = PowerProjection(pos, friendlyMoves);
                double threat = PowerProjection(pos, enemyMoves);
                return support / Math.Max(threat, 1.0);
            })
            .First();
    }
}
```

### Применимость

- ✅ Пошаговые стратегии
- ✅ Тактическая оценка позиций
- ✅ AI для поиска безопасных/агрессивных позиций
- ✅ Системы зонального контроля
- ✅ Адаптируется к любым играм с позиционной тактикой

---

## 3. Hexagonal Grid с Cubic Coordinates

**Файлы:** `src/map/location.hpp:32-177`

**Категория:** ⭐⭐⭐ Действительно ценная находка

### Описание

Элегантная система работы с гексагональной сеткой, поддерживающая как offset coordinates (x, y), так и cubic coordinates (q, r, s). Это стандартный паттерн из статьи Red Blob Games.

### Ключевые компоненты

#### Map Location
```cpp
struct map_location {
    int x, y;  // Offset coordinates

    // Конвертация в cubic coordinates
    cubic_location to_cubic() const {
        int q = x;
        int r = y - int((x - abs(x) % 2) / 2);
        int s = -q - r;
        return {q, r, s};
    }

    // Конвертация из cubic coordinates
    static map_location from_cubic(cubic_location h) {
        int x = h.q;
        int y = h.r + int((h.q - abs(h.q) % 2) / 2);
        return map_location(x, y);
    }

    // Векторная арифметика для гексов
    map_location vector_sum(const map_location& a);
    map_location vector_negation() const;

    // Направления
    enum class direction {
        north, north_east, south_east,
        south, south_west, north_west,
        indeterminate
    };

    // Получить локацию в направлении
    map_location get_direction(direction dir, unsigned int n = 1u) const;

    // Rotation вокруг центра
    map_location rotate_right_around_center(const map_location& center, int k) const;

    // Получить кольцо гексов
    std::vector<map_location> get_ring(int min, int max) const;
};
```

### Важные операции

#### Векторная арифметика
```cpp
// Сложение векторов (учитывает нечетность x)
map_location& vector_sum_assign(const map_location& a) {
    y += ((x & 1) && (a.x & 1));  // +1 если оба x нечетные
    x += a.x;
    y += a.y;
    return *this;
}

// Отрицание вектора
map_location vector_negation() const {
    return map_location(-x, -y - (x & 1));  // -1 если x нечетное
}
```

#### Rotation
```cpp
map_location rotate_right_around_center(const map_location& center, int k) const {
    // Преобразование в cubic
    cubic_location cubic = ((*this) - center).to_cubic();

    // Поворот в cubic coordinates
    for (int i = 0; i < k; i++) {
        cubic = {-cubic.s, -cubic.q, -cubic.r};
    }

    // Обратно в offset + центр
    return from_cubic(cubic) + center;
}
```

### Адаптация для C#/Godot

```csharp
public struct HexLocation
{
    public int Q { get; set; }  // Column
    public int R { get; set; }  // Row

    // Cubic coordinates (q + r + s = 0)
    public int S => -Q - R;

    // Направления
    public enum Direction { N, NE, SE, S, SW, NW }

    // Получить соседа
    public HexLocation GetNeighbor(Direction dir)
    {
        return dir switch
        {
            Direction.N  => new HexLocation(Q,     R - 1),
            Direction.NE => new HexLocation(Q + 1, R - 1),
            Direction.SE => new HexLocation(Q + 1, R),
            Direction.S  => new HexLocation(Q,     R + 1),
            Direction.SW => new HexLocation(Q - 1, R + 1),
            Direction.NW => new HexLocation(Q - 1, R),
            _ => this
        };
    }

    // Расстояние между гексами
    public int Distance(HexLocation other)
    {
        return (Math.Abs(Q - other.Q) +
                Math.Abs(R - other.R) +
                Math.Abs(S - other.S)) / 2;
    }

    // Поворот вокруг центра (по часовой стрелке)
    public HexLocation RotateAround(HexLocation center, int steps)
    {
        var relative = this - center;

        for (int i = 0; i < (steps % 6 + 6) % 6; i++)
        {
            // Поворот на 60° в cubic coordinates: (q,r,s) -> (-s,-q,-r)
            var temp = relative;
            relative = new HexLocation(-temp.S, -temp.Q);
        }

        return relative + center;
    }

    // Получить кольцо гексов на расстоянии radius
    public List<HexLocation> GetRing(int radius)
    {
        if (radius == 0) return new List<HexLocation> { this };

        var results = new List<HexLocation>();
        var hex = this + new HexLocation(0, -radius);  // Начать с севера

        for (int i = 0; i < 6; i++)
        {
            for (int j = 0; j < radius; j++)
            {
                results.Add(hex);
                hex = hex.GetNeighbor((Direction)i);
            }
        }

        return results;
    }

    // Операторы
    public static HexLocation operator +(HexLocation a, HexLocation b)
        => new HexLocation(a.Q + b.Q, a.R + b.R);

    public static HexLocation operator -(HexLocation a, HexLocation b)
        => new HexLocation(a.Q - b.Q, a.R - b.R);
}

// Конвертация в/из offset coordinates для рендеринга
public static class HexConverter
{
    public static Vector2 HexToPixel(HexLocation hex, float size)
    {
        float x = size * (3f/2f * hex.Q);
        float y = size * (Mathf.Sqrt(3f)/2f * hex.Q + Mathf.Sqrt(3f) * hex.R);
        return new Vector2(x, y);
    }

    public static HexLocation PixelToHex(Vector2 pixel, float size)
    {
        float q = (2f/3f * pixel.X) / size;
        float r = (-1f/3f * pixel.X + Mathf.Sqrt(3f)/3f * pixel.Y) / size;
        return RoundHex(q, r);
    }

    private static HexLocation RoundHex(float q, float r)
    {
        float s = -q - r;

        int rq = Mathf.RoundToInt(q);
        int rr = Mathf.RoundToInt(r);
        int rs = Mathf.RoundToInt(s);

        float q_diff = Mathf.Abs(rq - q);
        float r_diff = Mathf.Abs(rr - r);
        float s_diff = Mathf.Abs(rs - s);

        if (q_diff > r_diff && q_diff > s_diff)
            rq = -rr - rs;
        else if (r_diff > s_diff)
            rr = -rq - rs;

        return new HexLocation(rq, rr);
    }
}
```

### Применимость

- ✅ Любые игры с гексагональной сеткой
- ✅ Пошаговые стратегии
- ✅ Тактические RPG
- ✅ Board games
- ✅ Универсальное решение, легко адаптируется

---

## 4. Combat Probability Matrix - Система предсказания боя

**Файлы:** `src/attack_prediction.cpp:96-349`

**Категория:** ⭐⭐ Полезная находка для специфичных случаев

### Описание

Сложная система для точного расчета вероятностей исходов боя с учетом множества факторов: HP, damage, special abilities (poison, slow, drain, swarm).

### Ключевые компоненты

#### Combat Slice
```cpp
// Описывает один сценарий боя (для swarm атак)
struct combat_slice {
    unsigned begin_hp;    // Диапазон HP для этого slice
    unsigned end_hp;
    double prob;          // Вероятность этого сценария
    unsigned strikes;     // Количество атак в этом сценарии
};
```

#### Probability Matrix
```cpp
class prob_matrix {
    // 4 плоскости для состояний:
    enum { NEITHER_SLOWED, A_SLOWED, B_SLOWED, BOTH_SLOWED };

    // Sparse matrix для оптимизации
    std::unique_ptr<double[]> plane_[NUM_PLANES];

    // Операции сдвига (когда юнит получает урон)
    void shift_cols(unsigned dst, unsigned src, unsigned damage,
                   double prob, int drain_constant, int drain_percent);
    void shift_rows(unsigned dst, unsigned src, unsigned damage,
                   double prob, int drain_constant, int drain_percent);

    // Monte Carlo симуляция
    void record_monte_carlo_result(unsigned a_hp, unsigned b_hp,
                                   bool a_slowed, bool b_slowed);

    // Вероятность нулевых HP
    double prob_of_zero(bool check_a, bool check_b) const;
};
```

### Особенности реализации

1. **4D матрица** - учитывает slowed состояния обоих юнитов
2. **Sparse matrix** - оптимизация памяти и производительности
3. **Swarm поддержка** - разбивает бой на slices по HP
4. **Drain эффекты** - учитывает восстановление HP
5. **Monte Carlo fallback** - для сложных случаев

### Упрощенная адаптация для C#/Godot

```csharp
// Упрощенная версия без всех эффектов
public class CombatSimulator
{
    public struct CombatResult
    {
        public double AttackerWinProbability;
        public double DefenderWinProbability;
        public double DrawProbability;
        public int AttackerExpectedHP;
        public int DefenderExpectedHP;
    }

    // Простая Monte Carlo симуляция (быстрая и достаточная для большинства случаев)
    public CombatResult SimulateCombat(Unit attacker, Unit defender, int iterations = 1000)
    {
        int attackerWins = 0;
        int defenderWins = 0;
        int totalAttackerHP = 0;
        int totalDefenderHP = 0;

        for (int i = 0; i < iterations; i++)
        {
            var (aHP, dHP) = SimulateSingleCombat(attacker, defender);

            totalAttackerHP += aHP;
            totalDefenderHP += dHP;

            if (aHP > 0 && dHP == 0) attackerWins++;
            else if (dHP > 0 && aHP == 0) defenderWins++;
        }

        return new CombatResult
        {
            AttackerWinProbability = attackerWins / (double)iterations,
            DefenderWinProbability = defenderWins / (double)iterations,
            DrawProbability = (iterations - attackerWins - defenderWins) / (double)iterations,
            AttackerExpectedHP = totalAttackerHP / iterations,
            DefenderExpectedHP = totalDefenderHP / iterations
        };
    }

    private (int attackerHP, int defenderHP) SimulateSingleCombat(Unit a, Unit d)
    {
        int aHP = a.HP;
        int dHP = d.HP;
        Random rng = new Random();

        // Простая симуляция раундов
        while (aHP > 0 && dHP > 0)
        {
            // Атакующий бьет
            if (rng.Next(100) < a.HitChance)
            {
                dHP -= a.Damage;
            }

            if (dHP <= 0) break;

            // Защищающийся контратакует
            if (rng.Next(100) < d.HitChance)
            {
                aHP -= d.Damage;
            }
        }

        return (Math.Max(0, aHP), Math.Max(0, dHP));
    }
}

// AI использует это для оценки атак
public class AttackEvaluator
{
    private CombatSimulator _simulator = new();

    public double EvaluateAttack(Unit attacker, Unit defender)
    {
        var result = _simulator.SimulateCombat(attacker, defender);

        // Оценка на основе:
        // - Вероятности победы
        // - Ожидаемых потерь HP
        // - Ценности юнитов
        double score = result.AttackerWinProbability * defender.Value
                     - result.DefenderWinProbability * attacker.Value
                     - (attacker.HP - result.AttackerExpectedHP) * 0.1;

        return score;
    }
}
```

### Применимость

- ✅ Пошаговые стратегии с детальной боевой системой
- ✅ AI, требующий точной оценки боя
- ⚠️ Для простых игр достаточно Monte Carlo симуляции
- ⚠️ Полная реализация сложна, но упрощенная версия универсальна

---

## 5. Cave Map Generator - Процедурная генерация пещер

**Файлы:** `src/generators/cave_map_generator.cpp`

**Категория:** ⭐⭐ Полезная находка для процедурной генерации

### Описание

Система генерации пещер на основе комнат (chambers) и проходов (passages). Использует A* для соединения комнат с параметрами windiness (извилистость) и laziness (склонность проходить через пустоту vs прокладывать новые туннели).

### Архитектура

```
1. Генерация комнат (chambers)
   ↓
2. Размещение комнат на карте (рекурсивно с jagged edges)
   ↓
3. Генерация проходов между комнатами (A* с кастомным cost calculator)
   ↓
4. Размещение контента (стартовые позиции, предметы, деревни)
```

### Ключевые компоненты

#### Chamber (Комната)
```cpp
struct chamber {
    map_location center;
    std::set<map_location> locs;  // Все клетки комнаты
    const config* items;           // Предметы для размещения
};

// Рекурсивное построение комнаты
void build_chamber(map_location loc, std::set<map_location>& locs,
                  size_t size, size_t jagged) {
    if (size == 0 || locs.count(loc) || !on_board(loc)) return;

    locs.insert(loc);

    for (auto& adj : get_adjacent_tiles(loc)) {
        // jagged определяет шанс распространения
        if (rng() % 100 < (100 - jagged)) {
            build_chamber(adj, locs, size - 1, jagged);
        }
    }
}
```

#### Passage Path Calculator
```cpp
struct passage_path_calculator : cost_calculator {
    double laziness_;   // Стоимость прокладки нового туннеля
    size_t windiness_;  // Множитель случайности для извилистости

    virtual double cost(const map_location& loc, const double) const {
        double res = 1.0;

        // Если клетка - стена, увеличить стоимость
        if (map[loc] == wall_) {
            res = laziness_;  // Например, 2.0-10.0
        }

        // Добавить случайность для извилистости
        if (windiness_ > 1) {
            res *= (rng() % windiness_);  // Например, 0-5
        }

        return res;
    }
};

// Генерация прохода
void place_passage(const passage& p) {
    passage_path_calculator calc(map_, wall_,
                                 p.laziness, p.windiness, rng_);

    // A* от src к dst
    plain_route route = a_star_search(p.src, p.dst,
                                     10000.0, calc,
                                     width_, height_);

    // Расширить путь в туннель с учетом ширины
    for (auto& step : route.steps) {
        std::set<map_location> locs;
        build_chamber(step, locs, p.width, p.jagged);

        for (auto& loc : locs) {
            set_terrain(loc, clear_);
        }
    }
}
```

### Параметры настройки

```cpp
// Конфигурация комнаты
[chamber]
    x=1-20           # Диапазон X координат
    y=1-20           # Диапазон Y координат
    size=5           # Размер комнаты (итераций роста)
    jagged=20        # Процент "зазубренности" (0-100)
    chance=100       # Шанс появления комнаты
    id="start"       # ID для связи с проходами

    [passage]
        destination="end"
        width=2       # Ширина прохода
        jagged=10     # Зазубренность прохода
        windiness=3   # Извилистость (1 = прямая линия)
        laziness=2.0  # Склонность использовать существующие пути
        chance=100    # Шанс появления прохода
    [/passage]
[/chamber]
```

### Адаптация для C#/Godot

```csharp
public class CaveGenerator
{
    public class Chamber
    {
        public Vector2I Center;
        public HashSet<Vector2I> Tiles = new();
    }

    private Random _rng = new();

    // Рекурсивное построение комнаты
    public Chamber BuildChamber(Vector2I center, int size, int jagged)
    {
        var chamber = new Chamber { Center = center };
        BuildChamberRecursive(center, chamber.Tiles, size, jagged);
        return chamber;
    }

    private void BuildChamberRecursive(Vector2I loc, HashSet<Vector2I> tiles,
                                      int size, int jagged)
    {
        if (size == 0 || tiles.Contains(loc) || !IsOnBoard(loc)) return;

        tiles.Add(loc);

        foreach (var neighbor in GetNeighbors(loc))
        {
            // Шанс продолжить рост
            if (_rng.Next(100) < (100 - jagged))
            {
                BuildChamberRecursive(neighbor, tiles, size - 1, jagged);
            }
        }
    }

    // Cost calculator для A*
    private class PassageCostCalculator
    {
        private TileMap _map;
        private double _laziness;
        private int _windiness;
        private Random _rng;

        public double GetCost(Vector2I tile)
        {
            double cost = 1.0;

            // Если нужно прокладывать туннель - дороже
            if (_map.IsWall(tile))
            {
                cost = _laziness;
            }

            // Добавить случайность для извилистости
            if (_windiness > 1)
            {
                cost *= _rng.Next(1, _windiness + 1);
            }

            return cost;
        }
    }

    // Генерация прохода между комнатами
    public List<Vector2I> GeneratePassage(Vector2I from, Vector2I to,
                                         double laziness = 2.0,
                                         int windiness = 3)
    {
        var calculator = new PassageCostCalculator
        {
            _map = this._map,
            _laziness = laziness,
            _windiness = windiness,
            _rng = _rng
        };

        // A* с кастомным cost calculator
        var path = AStar.FindPath(from, to, calculator.GetCost);
        return path;
    }

    // Полная генерация пещеры
    public void Generate(int numChambers, int minSize, int maxSize)
    {
        var chambers = new List<Chamber>();

        // 1. Генерация комнат
        for (int i = 0; i < numChambers; i++)
        {
            var center = new Vector2I(
                _rng.Next(5, Width - 5),
                _rng.Next(5, Height - 5)
            );

            int size = _rng.Next(minSize, maxSize + 1);
            int jagged = _rng.Next(10, 40);

            chambers.Add(BuildChamber(center, size, jagged));
        }

        // 2. Размещение комнат
        foreach (var chamber in chambers)
        {
            foreach (var tile in chamber.Tiles)
            {
                SetTile(tile, TileType.Floor);
            }
        }

        // 3. Соединение комнат проходами
        for (int i = 0; i < chambers.Count - 1; i++)
        {
            var passage = GeneratePassage(
                chambers[i].Center,
                chambers[i + 1].Center,
                laziness: 2.0,
                windiness: 3
            );

            // Расширить путь в туннель
            foreach (var tile in passage)
            {
                var tunnel = BuildChamber(tile, size: 2, jagged: 30);
                foreach (var t in tunnel.Tiles)
                {
                    SetTile(t, TileType.Floor);
                }
            }
        }
    }
}
```

### Параметры для интересных результатов

```csharp
// Органические пещеры
new CaveGeneratorConfig
{
    Laziness = 3.0,    // Предпочитает прокладывать по существующим путям
    Windiness = 5,     // Очень извилистые проходы
    ChamberJagged = 40 // Неровные края комнат
}

// Регулярные туннели
new CaveGeneratorConfig
{
    Laziness = 1.5,    // Легко прокладывает новые туннели
    Windiness = 1,     // Прямые проходы
    ChamberJagged = 10 // Ровные комнаты
}

// Лабиринт
new CaveGeneratorConfig
{
    Laziness = 10.0,   // Крайне неохотно прокладывает новые туннели
    Windiness = 8,     // Максимальная извилистость
    ChamberJagged = 50 // Максимально неровные комнаты
}
```

### Применимость

- ✅ Рогалики и dungeon crawlers
- ✅ Подземелья в RPG
- ✅ Пещеры в стратегиях
- ✅ Любые игры с процедурной генерацией уровней
- ⚠️ Требует адаптации для других типов уровней (не только пещеры)

---

## Общие выводы

### Наиболее универсальные паттерны

1. **Candidate Action System** - применим в любой игре с AI
2. **Power Projection** - универсальная метрика для тактических игр
3. **Hexagonal Grid** - стандартное решение для hex-based игр

### Специализированные решения

4. **Combat Probability Matrix** - для игр с детальной боевой системой
5. **Cave Generator** - для процедурной генерации пещер/подземелий

### Рекомендации по использованию

- Для пошаговой стратегии на Godot: внедрить 1, 2, 3
- Для тактической RPG: 1, 2, 3, 4
- Для рогалика: 3, 5
- Для глобальной стратегии с тактическими боями: все паттерны применимы

### Качество кода Battle for Wesnoth

- ✅ Чистая архитектура с разделением ответственности
- ✅ Хорошо документированный код
- ✅ Проверенные временем решения (проект существует с 2003 года)
- ✅ Оптимизации на уровне производительности (sparse matrices, кеширование)
- ⚠️ Местами сложность из-за legacy кода

---

## Источники

- Battle for Wesnoth GitHub: https://github.com/wesnoth/wesnoth
- Red Blob Games (Hexagonal Grids): https://www.redblobgames.com/grids/hexagons/
- Wesnoth AI Documentation: https://wiki.wesnoth.org/AI_Recruitment

## Дата исследования

31 октября 2025

## Автор исследования

Claude (Claude-sonnet-4-5)
