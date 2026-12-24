# Алгоритмы сортировки

### Пузырьковая сортировка (Bubble Sort)

```python
def bubble_sort(values: Iterable[Any]) -> list[Any]:
    arr = list(values)
    n = len(arr)
    for i in range(n - 1):
        swapped = False
        for j in range(n - 1 - i):
            if arr[j] > arr[j + 1]:
                arr[j], arr[j + 1] = (arr[j + 1], arr[j])
                swapped = True
        if not swapped:
            break
    return arr
```

### Шейкерная сортировка / сортировка перемешиванием (Cocktail Shaker Sort)

```python
def cocktail_shaker_sort(values: Iterable[Any]) -> list[Any]:
    arr = list(values)
    left, right = (0, len(arr) - 1)
    while left < right:
        swapped = False
        for i in range(left, right):
            if arr[i] > arr[i + 1]:
                arr[i], arr[i + 1] = (arr[i + 1], arr[i])
                swapped = True
        right -= 1
        if not swapped:
            break
        swapped = False
        for i in range(right, left, -1):
            if arr[i - 1] > arr[i]:
                arr[i - 1], arr[i] = (arr[i], arr[i - 1])
                swapped = True
        left += 1
        if not swapped:
            break
    return arr
```

### Сортировка выбором (Selection Sort)

```python
def selection_sort(values: Iterable[Any]) -> list[Any]:
    arr = list(values)
    n = len(arr)
    for i in range(n - 1):
        min_index = i
        for j in range(i + 1, n):
            if arr[j] < arr[min_index]:
                min_index = j
        if min_index != i:
            arr[i], arr[min_index] = (arr[min_index], arr[i])
    return arr
```

### Сортировка вставками (Insertion Sort)

```python
def insertion_sort(values: Iterable[Any]) -> list[Any]:
    arr = list(values)
    insertion_sort_range(arr, 0, len(arr))
    return arr

def insertion_sort_range(arr: list[Any], lo: int, hi: int) -> None:
    for i in range(lo + 1, hi):
        key = arr[i]
        j = i - 1
        while j >= lo and arr[j] > key:
            arr[j + 1] = arr[j]
            j -= 1
        arr[j + 1] = key
```

### Сортировка Шелла (Shell Sort)

```python
def shell_sort(values: Iterable[Any]) -> list[Any]:
    arr = list(values)
    n = len(arr)
    gap = n // 2
    while gap > 0:
        for i in range(gap, n):
            key = arr[i]
            j = i
            while j >= gap and arr[j - gap] > key:
                arr[j] = arr[j - gap]
                j -= gap
            arr[j] = key
        gap //= 2
    return arr
```

### Быстрая сортировка (Quick Sort)

```python
def quick_sort(values: Iterable[Any]) -> list[Any]:
    arr = list(values)
    _quick_sort_range(arr, 0, len(arr) - 1)
    return arr

def _hoare_partition(arr: list[Any], lo: int, hi: int) -> int:
    pivot = arr[(lo + hi) // 2]
    i, j = (lo - 1, hi + 1)
    while True:
        i += 1
        while arr[i] < pivot:
            i += 1
        j -= 1
        while arr[j] > pivot:
            j -= 1
        if i >= j:
            return j
        arr[i], arr[j] = (arr[j], arr[i])

def _quick_sort_range(arr: list[Any], lo: int, hi: int) -> None:
    if lo >= hi:
        return
    split = _hoare_partition(arr, lo, hi)
    _quick_sort_range(arr, lo, split)
    _quick_sort_range(arr, split + 1, hi)
```

### Сортировка слиянием (Merge Sort)

```python
def merge_sort(values: Iterable[Any]) -> list[Any]:
    arr = list(values)
    if len(arr) <= 1:
        return arr
    mid = len(arr) // 2
    return _merge(merge_sort(arr[:mid]), merge_sort(arr[mid:]))

def _merge(left: list[Any], right: list[Any]) -> list[Any]:
    merged: list[Any] = []
    i = j = 0
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            merged.append(left[i])
            i += 1
        else:
            merged.append(right[j])
            j += 1
    merged.extend(left[i:])
    merged.extend(right[j:])
    return merged
```

### Пирамидальная сортировка / сортировка кучей (Heap Sort)

```python
def heap_sort(values: Iterable[Any]) -> list[Any]:
    arr = list(values)
    n = len(arr)
    for i in range(n // 2 - 1, -1, -1):
        _sift_down_max(arr, i, n)
    for end in range(n - 1, 0, -1):
        arr[0], arr[end] = (arr[end], arr[0])
        _sift_down_max(arr, 0, end)
    return arr

def _sift_down_max(arr: list[Any], root: int, size: int) -> None:
    while True:
        left = 2 * root + 1
        largest = root
        if left < size and arr[left] > arr[largest]:
            largest = left
        if left + 1 < size and arr[left + 1] > arr[largest]:
            largest = left + 1
        if largest == root:
            return
        arr[root], arr[largest] = (arr[largest], arr[root])
        root = largest
```

### Сортировка подсчётом (Counting Sort)

```python
def counting_sort(values: Iterable[int]) -> list[int]:
    arr = list(values)
    if not arr:
        return []
    low, high = (min(arr), max(arr))
    counts = [0] * (high - low + 1)
    for value in arr:
        counts[value - low] += 1
    result: list[int] = []
    for offset, count in enumerate(counts):
        if count:
            result.extend([low + offset] * count)
    return result
```

### Поразрядная сортировка (Radix Sort)

```python
def radix_sort(values: Iterable[int]) -> list[int]:
    arr = list(values)
    negatives = [-x for x in arr if x < 0]
    positives = [x for x in arr if x >= 0]
    sorted_pos = _radix_sort_nonnegative(positives)
    sorted_neg = [-x for x in reversed(_radix_sort_nonnegative(negatives))]
    return sorted_neg + sorted_pos

def _radix_sort_nonnegative(arr: list[int]) -> list[int]:
    if not arr:
        return []
    max_value = max(arr)
    exponent = 1
    result = arr[:]
    while max_value // exponent > 0:
        buckets: list[list[int]] = [[] for _ in range(10)]
        for value in result:
            buckets[value // exponent % 10].append(value)
        result = [value for bucket in buckets for value in bucket]
        exponent *= 10
    return result
```

### Блочная / карманная сортировка (Bucket Sort)

```python
def bucket_sort(values: Iterable[float], bucket_count: int | None=None) -> list[float]:
    arr = list(values)
    n = len(arr)
    if n <= 1:
        return arr
    low, high = (min(arr), max(arr))
    if low == high:
        return arr[:]
    k = bucket_count or max(1, n)
    buckets: list[list[float]] = [[] for _ in range(k)]
    span = high - low
    for value in arr:
        index = int((value - low) / span * k)
        if index == k:
            index = k - 1
        buckets[index].append(value)
    result: list[float] = []
    for bucket in buckets:
        if bucket:
            insertion_sort_range(bucket, 0, len(bucket))
            result.extend(bucket)
    return result

def insertion_sort_range(arr: list[Any], lo: int, hi: int) -> None:
    for i in range(lo + 1, hi):
        key = arr[i]
        j = i - 1
        while j >= lo and arr[j] > key:
            arr[j + 1] = arr[j]
            j -= 1
        arr[j + 1] = key
```

### Сортировка Timsort (гибридная: вставки + слияние)

```python
def timsort(values: Iterable[Any]) -> list[Any]:
    arr = list(values)
    n = len(arr)
    if n <= 1:
        return arr
    min_run = _min_run_length(n)
    runs: list[list[int]] = []
    i = 0
    while i < n:
        run_len = _count_and_reverse_run(arr, i)
        if run_len < min_run:
            run_len = min(min_run, n - i)
            insertion_sort_range(arr, i, i + run_len)
        runs.append([i, run_len])
        i += run_len
        while len(runs) >= 2:
            if len(runs) >= 3 and runs[-3][1] <= runs[-2][1] + runs[-1][1]:
                if runs[-3][1] < runs[-1][1]:
                    _merge_runs(arr, runs, len(runs) - 3)
                else:
                    _merge_runs(arr, runs, len(runs) - 2)
            elif runs[-2][1] <= runs[-1][1]:
                _merge_runs(arr, runs, len(runs) - 2)
            else:
                break
    while len(runs) >= 2:
        _merge_runs(arr, runs, len(runs) - 2)
    return arr

def _count_and_reverse_run(arr: list[Any], lo: int) -> int:
    hi = lo + 1
    if hi == len(arr):
        return 1
    if arr[hi] < arr[lo]:
        while hi < len(arr) and arr[hi] < arr[hi - 1]:
            hi += 1
        arr[lo:hi] = reversed(arr[lo:hi])
    else:
        while hi < len(arr) and arr[hi] >= arr[hi - 1]:
            hi += 1
    return hi - lo

def _min_run_length(n: int) -> int:
    r = 0
    while n >= 64:
        r |= n & 1
        n >>= 1
    return n + r

def _merge_runs(arr: list[Any], runs: list[list[int]], index: int) -> None:
    start, len_a = runs[index]
    _, len_b = runs[index + 1]
    merged = _merge(arr[start:start + len_a], arr[start + len_a:start + len_a + len_b])
    arr[start:start + len_a + len_b] = merged
    runs[index] = [start, len_a + len_b]
    del runs[index + 1]

def _merge(left: list[Any], right: list[Any]) -> list[Any]:
    merged: list[Any] = []
    i = j = 0
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            merged.append(left[i])
            i += 1
        else:
            merged.append(right[j])
            j += 1
    merged.extend(left[i:])
    merged.extend(right[j:])
    return merged

def insertion_sort_range(arr: list[Any], lo: int, hi: int) -> None:
    for i in range(lo + 1, hi):
        key = arr[i]
        j = i - 1
        while j >= lo and arr[j] > key:
            arr[j + 1] = arr[j]
            j -= 1
        arr[j + 1] = key
```

### Интроспективная сортировка (Introsort)

```python
_SMALL_PARTITION = 16

def introsort(values: Iterable[Any]) -> list[Any]:
    arr = list(values)
    n = len(arr)
    if n > 1:
        depth_limit = 2 * (n.bit_length() - 1)
        _intro_sort_range(arr, 0, n - 1, depth_limit)
    return arr

def _intro_sort_range(arr: list[Any], lo: int, hi: int, depth_limit: int) -> None:
    size = hi - lo + 1
    if size <= 1:
        return
    if size <= _SMALL_PARTITION:
        insertion_sort_range(arr, lo, hi + 1)
        return
    if depth_limit == 0:
        _heap_sort_range(arr, lo, hi)
        return
    split = _hoare_partition(arr, lo, hi)
    _intro_sort_range(arr, lo, split, depth_limit - 1)
    _intro_sort_range(arr, split + 1, hi, depth_limit - 1)

def _heap_sort_range(arr: list[Any], lo: int, hi: int) -> None:
    n = hi - lo + 1

    def sift(root: int, size: int) -> None:
        while True:
            left = 2 * root + 1
            largest = root
            if left < size and arr[lo + left] > arr[lo + largest]:
                largest = left
            if left + 1 < size and arr[lo + left + 1] > arr[lo + largest]:
                largest = left + 1
            if largest == root:
                return
            arr[lo + root], arr[lo + largest] = (arr[lo + largest], arr[lo + root])
            root = largest
    for i in range(n // 2 - 1, -1, -1):
        sift(i, n)
    for end in range(n - 1, 0, -1):
        arr[lo], arr[lo + end] = (arr[lo + end], arr[lo])
        sift(0, end)

def _hoare_partition(arr: list[Any], lo: int, hi: int) -> int:
    pivot = arr[(lo + hi) // 2]
    i, j = (lo - 1, hi + 1)
    while True:
        i += 1
        while arr[i] < pivot:
            i += 1
        j -= 1
        while arr[j] > pivot:
            j -= 1
        if i >= j:
            return j
        arr[i], arr[j] = (arr[j], arr[i])

def insertion_sort_range(arr: list[Any], lo: int, hi: int) -> None:
    for i in range(lo + 1, hi):
        key = arr[i]
        j = i - 1
        while j >= lo and arr[j] > key:
            arr[j + 1] = arr[j]
            j -= 1
        arr[j + 1] = key
```

### Гномья сортировка (Gnome Sort)

```python
def gnome_sort(values: Iterable[Any]) -> list[Any]:
    arr = list(values)
    i = 0
    n = len(arr)
    while i < n:
        if i == 0 or arr[i - 1] <= arr[i]:
            i += 1
        else:
            arr[i - 1], arr[i] = (arr[i], arr[i - 1])
            i -= 1
    return arr
```

### Сортировка расчёской (Comb Sort)

```python
def comb_sort(values: Iterable[Any], shrink: float=1.3) -> list[Any]:
    arr = list(values)
    n = len(arr)
    gap = n
    swapped = True
    while gap > 1 or swapped:
        gap = max(1, int(gap / shrink))
        swapped = False
        for i in range(n - gap):
            if arr[i] > arr[i + gap]:
                arr[i], arr[i + gap] = (arr[i + gap], arr[i])
                swapped = True
    return arr
```

# Алгоритмы поиска

### Линейный / последовательный поиск (Linear Search)

```python
def linear_search(arr: Sequence[Any], target: Any) -> int:
    for i, value in enumerate(arr):
        if value == target:
            return i
    return -1
```

### Бинарный / двоичный поиск (Binary Search)

```python
def binary_search(arr: Sequence[Any], target: Any) -> int:
    lo, hi = (0, len(arr) - 1)
    while lo <= hi:
        mid = (lo + hi) // 2
        if arr[mid] == target:
            return mid
        if arr[mid] < target:
            lo = mid + 1
        else:
            hi = mid - 1
    return -1
```

### Тернарный / троичный поиск (Ternary Search)

```python
def ternary_search(arr: Sequence[Any], target: Any) -> int:
    lo, hi = (0, len(arr) - 1)
    while lo <= hi:
        mid1 = lo + (hi - lo) // 3
        mid2 = hi - (hi - lo) // 3
        if arr[mid1] == target:
            return mid1
        if arr[mid2] == target:
            return mid2
        if target < arr[mid1]:
            hi = mid1 - 1
        elif target > arr[mid2]:
            lo = mid2 + 1
        else:
            lo, hi = (mid1 + 1, mid2 - 1)
    return -1
```

### Поиск прыжками (Jump Search)

```python
def jump_search(arr: Sequence[Any], target: Any) -> int:
    n = len(arr)
    if n == 0:
        return -1
    step = int(math.isqrt(n)) or 1
    start = 0
    end = min(step, n) - 1
    while arr[end] < target:
        start = end + 1
        end = min(end + step, n - 1)
        if start >= n:
            return -1
    for i in range(start, end + 1):
        if arr[i] == target:
            return i
    return -1
```

### Интерполяционный поиск (Interpolation Search)

```python
def interpolation_search(arr: Sequence[int | float], target: int | float) -> int:
    lo, hi = (0, len(arr) - 1)
    while lo <= hi and arr[lo] <= target <= arr[hi]:
        if arr[lo] == arr[hi]:
            for i in range(lo, hi + 1):
                if arr[i] == target:
                    return i
            return -1
        pos = lo + int((target - arr[lo]) * (hi - lo) / (arr[hi] - arr[lo]))
        if arr[pos] == target:
            return pos
        if arr[pos] < target:
            lo = pos + 1
        else:
            hi = pos - 1
    return -1
```

### Экспоненциальный поиск (Exponential Search)

```python
def exponential_search(arr: Sequence[Any], target: Any) -> int:
    n = len(arr)
    if n == 0:
        return -1
    if arr[0] == target:
        return 0
    bound = 1
    while bound < n and arr[bound] < target:
        bound *= 2
    lo = bound // 2
    hi = min(bound, n - 1)
    while lo <= hi:
        mid = (lo + hi) // 2
        if arr[mid] == target:
            return mid
        if arr[mid] < target:
            lo = mid + 1
        else:
            hi = mid - 1
    return -1
```

### Поиск Фибоначчи (Fibonacci Search)

```python
def fibonacci_search(arr: Sequence[Any], target: Any) -> int:
    n = len(arr)
    if n == 0:
        return -1
    fib_prev, fib_curr = (0, 1)
    while fib_curr < n:
        fib_prev, fib_curr = (fib_curr, fib_prev + fib_curr)
    offset = -1
    while fib_curr > 1:
        i = min(offset + fib_prev, n - 1)
        if arr[i] < target:
            fib_curr, fib_prev = (fib_prev, fib_curr - fib_prev)
            offset = i
        elif arr[i] > target:
            fib_curr, fib_prev = (fib_curr - fib_prev, 2 * fib_prev - fib_curr)
        else:
            return i
    if fib_prev == 1 and offset + 1 < n and (arr[offset + 1] == target):
        return offset + 1
    return -1
```

### Поиск по хеш-таблице (Hash Table Lookup)

```python
def hash_table_lookup(table: Any, key: Any) -> Any:
    try:
        return table[key]
    except KeyError:
        return None
```

### Поиск в ширину (BFS — Breadth-First Search)

```python
def bfs_order(graph: Mapping[Any, Iterable[Any]], start: Any) -> list[Any]:
    visited = {start}
    order: list[Any] = []
    queue: deque[Any] = deque([start])
    while queue:
        node = queue.popleft()
        order.append(node)
        for neighbor in graph.get(node, ()):
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)
    return order

def bfs_shortest_path(graph: Mapping[Any, Iterable[Any]], start: Any, goal: Any) -> Optional[list[Any]]:
    if start == goal:
        return [start]
    visited = {start}
    parent: dict[Any, Any] = {}
    queue: deque[Any] = deque([start])
    while queue:
        node = queue.popleft()
        for neighbor in graph.get(node, ()):
            if neighbor in visited:
                continue
            visited.add(neighbor)
            parent[neighbor] = node
            if neighbor == goal:
                path = [goal]
                cur = goal
                while cur != start:
                    cur = parent[cur]
                    path.append(cur)
                return path[::-1]
            queue.append(neighbor)
    return None
```

### Поиск в глубину (DFS — Depth-First Search)

```python
def dfs_order(graph: Mapping[Any, Iterable[Any]], start: Any) -> list[Any]:
    visited = {start}
    order: list[Any] = []
    stack = [start]
    while stack:
        node = stack.pop()
        order.append(node)
        for neighbor in reversed(list(graph.get(node, ()))):
            if neighbor not in visited:
                visited.add(neighbor)
                stack.append(neighbor)
    return order

def dfs_recursive(graph: Mapping[Any, Iterable[Any]], start: Any) -> list[Any]:
    visited: set[Any] = set()
    order: list[Any] = []

    def visit(node: Any) -> None:
        visited.add(node)
        order.append(node)
        for neighbor in graph.get(node, ()):
            if neighbor not in visited:
                visit(neighbor)
    visit(start)
    return order
```

### Алгоритм Дейкстры (поиск кратчайшего пути)

```python
def dijkstra(graph: WeightedGraph, start: Any) -> tuple[dict[Any, float], dict[Any, Any]]:
    dist: dict[Any, float] = {start: 0}
    prev: dict[Any, Any] = {}
    heap: list[tuple[float, Any]] = [(0, start)]
    while heap:
        d, node = heapq.heappop(heap)
        if d > dist.get(node, math.inf):
            continue
        for neighbor, weight in graph.get(node, ()):
            new_dist = d + weight
            if new_dist < dist.get(neighbor, math.inf):
                dist[neighbor] = new_dist
                prev[neighbor] = node
                heapq.heappush(heap, (new_dist, neighbor))
    return (dist, prev)

def dijkstra_path(graph: WeightedGraph, start: Any, goal: Any) -> Optional[list[Any]]:
    dist, prev = dijkstra(graph, start)
    if goal not in dist:
        return None
    path = [goal]
    while path[-1] != start:
        path.append(prev[path[-1]])
    return path[::-1]
```

### Алгоритм A* (A-star)

```python
def a_star(graph: WeightedGraph, start: Any, goal: Any, heuristic: Callable[[Any], float]) -> Optional[list[Any]]:
    open_heap: list[tuple[float, float, Any]] = [(heuristic(start), 0, start)]
    g_score: dict[Any, float] = {start: 0}
    came_from: dict[Any, Any] = {}
    while open_heap:
        _, g, node = heapq.heappop(open_heap)
        if node == goal:
            path = [node]
            while node in came_from:
                node = came_from[node]
                path.append(node)
            return path[::-1]
        if g > g_score.get(node, math.inf):
            continue
        for neighbor, weight in graph.get(node, ()):
            tentative = g + weight
            if tentative < g_score.get(neighbor, math.inf):
                g_score[neighbor] = tentative
                came_from[neighbor] = node
                heapq.heappush(open_heap, (tentative + heuristic(neighbor), tentative, neighbor))
    return None
```

### Алгоритм Кнута — Морриса — Пратта (KMP — поиск подстроки)

```python
def kmp_search(text: str, pattern: str) -> list[int]:
    if not pattern:
        return list(range(len(text) + 1))
    pi = [0] * len(pattern)
    j = 0
    for i in range(1, len(pattern)):
        while j > 0 and pattern[i] != pattern[j]:
            j = pi[j - 1]
        if pattern[i] == pattern[j]:
            j += 1
        pi[i] = j
    result: list[int] = []
    j = 0
    for i, char in enumerate(text):
        while j > 0 and char != pattern[j]:
            j = pi[j - 1]
        if char == pattern[j]:
            j += 1
        if j == len(pattern):
            result.append(i - len(pattern) + 1)
            j = pi[j - 1]
    return result
```

### Алгоритм Бойера — Мура (поиск подстроки)

```python
def boyer_moore_search(text: str, pattern: str) -> list[int]:
    n, m = (len(text), len(pattern))
    if m == 0:
        return list(range(n + 1))
    if m > n:
        return []
    bad_char: dict[str, int] = {}
    for i, char in enumerate(pattern):
        bad_char[char] = i
    result: list[int] = []
    shift = 0
    while shift <= n - m:
        j = m - 1
        while j >= 0 and pattern[j] == text[shift + j]:
            j -= 1
        if j < 0:
            result.append(shift)
            shift += 1
        else:
            last = bad_char.get(text[shift + j], -1)
            shift += max(1, j - last)
    return result
```

### Алгоритм Рабина — Карпа (поиск подстроки)

```python
def rabin_karp_search(text: str, pattern: str, base: int=256, mod: int=1000000007) -> list[int]:
    n, m = (len(text), len(pattern))
    if m == 0:
        return list(range(n + 1))
    if m > n:
        return []
    max_power = pow(base, m - 1, mod)
    pattern_hash = 0
    window_hash = 0
    for i in range(m):
        pattern_hash = (pattern_hash * base + ord(pattern[i])) % mod
        window_hash = (window_hash * base + ord(text[i])) % mod
    result: list[int] = []
    for start in range(n - m + 1):
        if window_hash == pattern_hash and text[start:start + m] == pattern:
            result.append(start)
        if start < n - m:
            window_hash = ((window_hash - ord(text[start]) * max_power) * base + ord(text[start + m])) % mod
    return result
```

# Алгоритмы и методы добавления (вставки)

### Вставка в конец массива (Append / Push Back)

```python
def append_end(array: DynamicArray, value: Any) -> None:
    array.append(value)

class DynamicArray:

    def __init__(self, capacity: int=4, values: Iterable[Any]=()) -> None:
        self._capacity = max(1, int(capacity))
        self._data: list[Any] = [None] * self._capacity
        self._size = 0
        self.resize_events: list[tuple[int, int]] = []
        for value in values:
            self.append(value)

    def append(self, value: Any) -> None:
        if self._size == self._capacity:
            self._resize(self._capacity * 2)
        self._data[self._size] = value
        self._size += 1

    def _resize(self, new_capacity: int) -> None:
        new_capacity = max(new_capacity, self._size, 1)
        new_data: list[Any] = [None] * new_capacity
        new_data[:self._size] = self._data[:self._size]
        self.resize_events.append((self._capacity, new_capacity))
        self._data = new_data
        self._capacity = new_capacity
```

### Вставка в начало или середину массива со сдвигом элементов (Shift & Insert)

```python
def insert_with_shift(array: DynamicArray, index: int, value: Any) -> None:
    array.insert(index, value)

class DynamicArray:

    def __init__(self, capacity: int=4, values: Iterable[Any]=()) -> None:
        self._capacity = max(1, int(capacity))
        self._data: list[Any] = [None] * self._capacity
        self._size = 0
        self.resize_events: list[tuple[int, int]] = []
        for value in values:
            self.append(value)

    def insert(self, index: int, value: Any) -> None:
        if index < 0:
            index += self._size
        if not 0 <= index <= self._size:
            raise IndexError('индекс вне диапазона')
        if self._size == self._capacity:
            self._resize(self._capacity * 2)
        for i in range(self._size, index, -1):
            self._data[i] = self._data[i - 1]
        self._data[index] = value
        self._size += 1

    def _resize(self, new_capacity: int) -> None:
        new_capacity = max(new_capacity, self._size, 1)
        new_data: list[Any] = [None] * new_capacity
        new_data[:self._size] = self._data[:self._size]
        self.resize_events.append((self._capacity, new_capacity))
        self._data = new_data
        self._capacity = new_capacity
```

### Вставка с динамическим расширением / реаллокацией буфера (Dynamic Array Resizing)

```python
def dynamic_array_append(array: DynamicArray, value: Any) -> bool:
    resized = False
    if len(array) == array.capacity:
        array._resize(array.capacity * 2)
        resized = True
    array._data[len(array)] = value
    array._size += 1
    return resized

class DynamicArray:

    def __init__(self, capacity: int=4, values: Iterable[Any]=()) -> None:
        self._capacity = max(1, int(capacity))
        self._data: list[Any] = [None] * self._capacity
        self._size = 0
        self.resize_events: list[tuple[int, int]] = []
        for value in values:
            self.append(value)

    def _resize(self, new_capacity: int) -> None:
        new_capacity = max(new_capacity, self._size, 1)
        new_data: list[Any] = [None] * new_capacity
        new_data[:self._size] = self._data[:self._size]
        self.resize_events.append((self._capacity, new_capacity))
        self._data = new_data
        self._capacity = new_capacity
```

### Вставка в начало / конец / середину связного списка (перепривязка указателей)

```python
def linked_list_insert_front(lst: SinglyLinkedList, value: Any) -> ListNode:
    return lst.insert_front(value)

def linked_list_insert_end(lst: SinglyLinkedList, value: Any) -> ListNode:
    return lst.insert_end(value)

def linked_list_insert_after(node: ListNode, value: Any, lst: Optional[SinglyLinkedList]=None) -> ListNode:
    new_node = ListNode(value, node.next)
    node.next = new_node
    if lst is not None:
        lst.size += 1
    return new_node

class ListNode:

    __slots__ = ('value', 'next')

    def __init__(self, value: Any, next_node: Optional['ListNode']=None) -> None:
        self.value = value
        self.next = next_node

    def __repr__(self) -> str:
        return f'ListNode({self.value!r})'

class SinglyLinkedList:

    def __init__(self, values: Iterable[Any]=()) -> None:
        self.head: Optional[ListNode] = None
        self.size = 0
        for value in values:
            self.insert_end(value)

    def insert_front(self, value: Any) -> ListNode:
        self.head = ListNode(value, self.head)
        self.size += 1
        return self.head

    def insert_end(self, value: Any) -> ListNode:
        node = ListNode(value)
        if self.head is None:
            self.head = node
        else:
            cur = self.head
            while cur.next is not None:
                cur = cur.next
            cur.next = node
        self.size += 1
        return node

    def insert_after(self, node: ListNode, value: Any) -> ListNode:
        new_node = ListNode(value, node.next)
        node.next = new_node
        self.size += 1
        return new_node

    def insert_at(self, index: int, value: Any) -> ListNode:
        if index < 0:
            index += self.size
        if not 0 <= index <= self.size:
            raise IndexError('индекс вне диапазона')
        if index == self.size:
            return self.insert_end(value)
        if index == 0:
            return self.insert_front(value)
        prev = self.head
        for _ in range(index - 1):
            prev = prev.next
        return self.insert_after(prev, value)
```

### Вставка в стек (Push) и в очередь (Enqueue)

```python
def stack_push(stack: list[Any], value: Any) -> None:
    stack.append(value)

def queue_enqueue(queue: Queue | list[Any], value: Any) -> None:
    if isinstance(queue, Queue):
        queue.enqueue(value)
    else:
        queue.append(value)

class Queue:

    def __init__(self, capacity: int=8) -> None:
        self._data: list[Any] = [None] * max(1, capacity)
        self._head = 0
        self._size = 0

    def _resize(self, new_capacity: int) -> None:
        new_capacity = max(new_capacity, self._size, 1)
        new_data: list[Any] = [None] * new_capacity
        for i in range(self._size):
            new_data[i] = self._data[(self._head + i) % len(self._data)]
        self._data = new_data
        self._head = 0

    def enqueue(self, value: Any) -> None:
        if self._size == len(self._data):
            self._resize(len(self._data) * 2)
        tail = (self._head + self._size) % len(self._data)
        self._data[tail] = value
        self._size += 1
```

### Вставка в хеш-таблицу с разрешением коллизий (метод цепочек / открытая адресация)

```python
def hash_insert_chaining(table: HashTableChaining, key: Any, value: Any) -> None:
    table.insert(key, value)

def hash_insert_open_addressing(table: HashTableOpenAddressing, key: Any, value: Any) -> None:
    table.insert(key, value)

class _Sentinel:

    __slots__ = ('name',)

    def __init__(self, name: str) -> None:
        self.name = name

    def __repr__(self) -> str:
        return f'<{self.name}>'

EMPTY = _Sentinel('EMPTY')

TOMBSTONE = _Sentinel('TOMBSTONE')

class HashTableChaining:

    def __init__(self, capacity: int=8, load_factor: float=0.75) -> None:
        self._capacity = max(1, capacity)
        self._buckets: list[list[tuple[Any, Any]]] = [[] for _ in range(self._capacity)]
        self._load_factor = load_factor
        self._size = 0

    def _bucket_index(self, key: Any) -> int:
        return hash(key) % self._capacity

    def _rehash(self, new_capacity: int) -> None:
        old_buckets = self._buckets
        self._capacity = max(1, new_capacity)
        self._buckets = [[] for _ in range(self._capacity)]
        self._size = 0
        for bucket in old_buckets:
            for key, value in bucket:
                self.insert(key, value)

    def insert(self, key: Any, value: Any) -> None:
        bucket = self._buckets[self._bucket_index(key)]
        for i, (k, _v) in enumerate(bucket):
            if k == key:
                bucket[i] = (key, value)
                return
        bucket.append((key, value))
        self._size += 1
        if self._size > self._capacity * self._load_factor:
            self._rehash(self._capacity * 2)

class HashTableOpenAddressing:

    def __init__(self, capacity: int=8) -> None:
        self._capacity = max(1, capacity)
        self._keys: list[Any] = [EMPTY] * self._capacity
        self._values: list[Any] = [None] * self._capacity
        self._size = 0
        self._filled = 0

    def _rehash(self, new_capacity: int) -> None:
        old_keys, old_values = (self._keys, self._values)
        self._capacity = max(1, new_capacity)
        self._keys = [EMPTY] * self._capacity
        self._values = [None] * self._capacity
        self._size = 0
        self._filled = 0
        for k, v in zip(old_keys, old_values):
            if k is not EMPTY and k is not TOMBSTONE:
                self.insert(k, v)

    def insert(self, key: Any, value: Any) -> None:
        index = hash(key) % self._capacity
        first_tombstone = -1
        for _ in range(self._capacity):
            k = self._keys[index]
            if k is EMPTY:
                if first_tombstone != -1:
                    self._keys[first_tombstone] = key
                    self._values[first_tombstone] = value
                    self._size += 1
                else:
                    self._keys[index] = key
                    self._values[index] = value
                    self._size += 1
                    self._filled += 1
                break
            if k is TOMBSTONE:
                if first_tombstone == -1:
                    first_tombstone = index
            elif k == key:
                self._values[index] = value
                return
            index = (index + 1) % self._capacity
        if self._size + 1 > self._capacity * 0.75 or self._filled >= self._capacity:
            self._rehash(self._capacity * 2 if self._size + 1 > self._capacity * 0.75 else self._capacity)
            self.insert(key, value)
```

### Вставка в бинарное дерево поиска (BST Insertion)

```python
def bst_insert(root: Optional[TreeNode], key: Any) -> Optional[TreeNode]:
    if root is None:
        return TreeNode(key)
    node = root
    while True:
        if key < node.key:
            if node.left is None:
                node.left = TreeNode(key)
                return root
            node = node.left
        elif key > node.key:
            if node.right is None:
                node.right = TreeNode(key)
                return root
            node = node.right
        else:
            return root

class TreeNode:

    __slots__ = ('key', 'left', 'right')

    def __init__(self, key: Any) -> None:
        self.key = key
        self.left: Optional['TreeNode'] = None
        self.right: Optional['TreeNode'] = None
```

### Балансирующая вставка в деревья (повороты в АВЛ-дереве, перекрашивание в красно-чёрном дереве)

```python
RED = 'R'

BLACK = 'B'

class AVLNode:

    __slots__ = ('key', 'left', 'right', 'height')

    def __init__(self, key: Any) -> None:
        self.key = key
        self.left: Optional['AVLNode'] = None
        self.right: Optional['AVLNode'] = None
        self.height = 1

class AVLTree:

    def __init__(self, values: Iterable[Any]=()) -> None:
        self.root: Optional[AVLNode] = None
        for value in values:
            self.insert(value)

    def insert(self, key: Any) -> None:
        self.root = _avl_insert(self.root, key)

class RBNode:

    __slots__ = ('key', 'color', 'left', 'right', 'parent')

    def __init__(self, key: Any, color: str) -> None:
        self.key = key
        self.color = color
        self.left: 'RBNode' = self
        self.right: 'RBNode' = self
        self.parent: 'RBNode' = self

class RedBlackTree:

    def __init__(self, values: Iterable[Any]=()) -> None:
        self.nil = RBNode(None, BLACK)
        self.root: RBNode = self.nil
        self.size = 0
        for value in values:
            self.insert(value)

    def _rotate_left(self, x: RBNode) -> None:
        y = x.right
        x.right = y.left
        if y.left is not self.nil:
            y.left.parent = x
        y.parent = x.parent
        if x.parent is self.nil:
            self.root = y
        elif x is x.parent.left:
            x.parent.left = y
        else:
            x.parent.right = y
        y.left = x
        x.parent = y

    def _rotate_right(self, y: RBNode) -> None:
        x = y.left
        y.left = x.right
        if x.right is not self.nil:
            x.right.parent = y
        x.parent = y.parent
        if y.parent is self.nil:
            self.root = x
        elif y is y.parent.right:
            y.parent.right = x
        else:
            y.parent.left = x
        x.right = y
        y.parent = x

    def insert(self, key: Any) -> bool:
        parent: RBNode = self.nil
        node = self.root
        while node is not self.nil:
            parent = node
            if key < node.key:
                node = node.left
            elif key > node.key:
                node = node.right
            else:
                return False
        z = RBNode(key, RED)
        z.parent = parent
        if parent is self.nil:
            self.root = z
        elif key < parent.key:
            parent.left = z
        else:
            parent.right = z
        self._insert_fixup(z)
        self.size += 1
        return True

    def _insert_fixup(self, z: RBNode) -> None:
        while z.parent.color == RED:
            grandparent = z.parent.parent
            if z.parent is grandparent.left:
                uncle = grandparent.right
                if uncle.color == RED:
                    z.parent.color = BLACK
                    uncle.color = BLACK
                    grandparent.color = RED
                    z = grandparent
                else:
                    if z is z.parent.right:
                        z = z.parent
                        self._rotate_left(z)
                    z.parent.color = BLACK
                    z.parent.parent.color = RED
                    self._rotate_right(z.parent.parent)
            else:
                uncle = grandparent.left
                if uncle.color == RED:
                    z.parent.color = BLACK
                    uncle.color = BLACK
                    grandparent.color = RED
                    z = grandparent
                else:
                    if z is z.parent.left:
                        z = z.parent
                        self._rotate_right(z)
                    z.parent.color = BLACK
                    z.parent.parent.color = RED
                    self._rotate_left(z.parent.parent)
        self.root.color = BLACK

def _avl_h(node: Optional[AVLNode]) -> int:
    return node.height if node is not None else 0

def _avl_update(node: AVLNode) -> None:
    node.height = 1 + max(_avl_h(node.left), _avl_h(node.right))

def _avl_balance(node: Optional[AVLNode]) -> int:
    return _avl_h(node.left) - _avl_h(node.right) if node is not None else 0

def _rotate_right(y: AVLNode) -> AVLNode:
    x = y.left
    y.left = x.right
    x.right = y
    _avl_update(y)
    _avl_update(x)
    return x

def _rotate_left(x: AVLNode) -> AVLNode:
    y = x.right
    x.right = y.left
    y.left = x
    _avl_update(x)
    _avl_update(y)
    return y

def _avl_insert(node: Optional[AVLNode], key: Any) -> Optional[AVLNode]:
    if node is None:
        return AVLNode(key)
    if key < node.key:
        node.left = _avl_insert(node.left, key)
    elif key > node.key:
        node.right = _avl_insert(node.right, key)
    else:
        return node
    _avl_update(node)
    balance = _avl_balance(node)
    if balance > 1:
        if key > node.left.key:
            node.left = _rotate_left(node.left)
        return _rotate_right(node)
    if balance < -1:
        if key < node.right.key:
            node.right = _rotate_right(node.right)
        return _rotate_left(node)
    return node

def avl_insert(tree: AVLTree, key: Any) -> None:
    tree.insert(key)

def red_black_insert(tree: RedBlackTree, key: Any) -> bool:
    return tree.insert(key)
```

### Просеивание вверх при добавлении в двоичную кучу (Sift-Up / Heapify-Up)

```python
def sift_up(heap: list[Any], index: int) -> None:
    while index > 0:
        parent = (index - 1) // 2
        if heap[index] < heap[parent]:
            heap[index], heap[parent] = (heap[parent], heap[index])
            index = parent
        else:
            break

def heap_push(heap: list[Any], value: Any) -> None:
    heap.append(value)
    sift_up(heap, len(heap) - 1)
```

# Алгоритмы и методы удаления

### Удаление с конца массива (Pop Back)

```python
def pop_back(array: DynamicArray) -> Any:
    return array.pop_back()

class DynamicArray:

    def __init__(self, capacity: int=4, values: Iterable[Any]=()) -> None:
        self._capacity = max(1, int(capacity))
        self._data: list[Any] = [None] * self._capacity
        self._size = 0
        self.resize_events: list[tuple[int, int]] = []
        for value in values:
            self.append(value)

    def pop_back(self) -> Any:
        if self._size == 0:
            raise IndexError('массив пуст')
        self._size -= 1
        value = self._data[self._size]
        self._data[self._size] = None
        return value
```

### Удаление из начала или середины массива со сдвигом элементов (Shift & Delete)

```python
def delete_with_shift(array: DynamicArray, index: int) -> Any:
    return array.delete(index)

class DynamicArray:

    def __init__(self, capacity: int=4, values: Iterable[Any]=()) -> None:
        self._capacity = max(1, int(capacity))
        self._data: list[Any] = [None] * self._capacity
        self._size = 0
        self.resize_events: list[tuple[int, int]] = []
        for value in values:
            self.append(value)

    def delete(self, index: int) -> Any:
        index = self._normalize(index)
        value = self._data[index]
        for i in range(index, self._size - 1):
            self._data[i] = self._data[i + 1]
        self._size -= 1
        self._data[self._size] = None
        return value
```

### Удаление заменой на последний элемент — Swap-and-Pop (для неупорядоченных массивов)

```python
def swap_and_pop(array: DynamicArray, index: int) -> Any:
    return array.swap_and_pop(index)

class DynamicArray:

    def __init__(self, capacity: int=4, values: Iterable[Any]=()) -> None:
        self._capacity = max(1, int(capacity))
        self._data: list[Any] = [None] * self._capacity
        self._size = 0
        self.resize_events: list[tuple[int, int]] = []
        for value in values:
            self.append(value)

    def swap_and_pop(self, index: int) -> Any:
        index = self._normalize(index)
        value = self._data[index]
        last = self._data[self._size - 1]
        self._data[index] = last
        self._data[self._size - 1] = None
        self._size -= 1
        return value
```

### Ленивое удаление / пометка «надгробием» (Lazy Deletion / Tombstone — в хеш-таблицах и массивах)

```python
def lazy_delete(slots: list[Any], index: int) -> None:
    if not 0 <= index < len(slots):
        raise IndexError('индекс вне диапазона')
    slots[index] = TOMBSTONE

def is_alive(slots: list[Any], index: int) -> bool:
    return slots[index] is not TOMBSTONE and slots[index] is not None

def purge_tombstones(slots: list[Any]) -> list[Any]:
    return [value for value in slots if value is not TOMBSTONE and value is not None]

def hash_delete(table: HashTableChaining | HashTableOpenAddressing | dict[Any, Any], key: Any) -> None:
    if isinstance(table, (HashTableChaining, HashTableOpenAddressing)):
        table.delete(key)
    else:
        del table[key]

class _Sentinel:

    __slots__ = ('name',)

    def __init__(self, name: str) -> None:
        self.name = name

    def __repr__(self) -> str:
        return f'<{self.name}>'

EMPTY = _Sentinel('EMPTY')

TOMBSTONE = _Sentinel('TOMBSTONE')

class HashTableChaining:

    def __init__(self, capacity: int=8, load_factor: float=0.75) -> None:
        self._capacity = max(1, capacity)
        self._buckets: list[list[tuple[Any, Any]]] = [[] for _ in range(self._capacity)]
        self._load_factor = load_factor
        self._size = 0

    def delete(self, key: Any) -> None:
        bucket = self._buckets[self._bucket_index(key)]
        for i, (k, _v) in enumerate(bucket):
            if k == key:
                del bucket[i]
                self._size -= 1
                return
        raise KeyError(key)

class HashTableOpenAddressing:

    def __init__(self, capacity: int=8) -> None:
        self._capacity = max(1, capacity)
        self._keys: list[Any] = [EMPTY] * self._capacity
        self._values: list[Any] = [None] * self._capacity
        self._size = 0
        self._filled = 0

    def delete(self, key: Any) -> None:
        index = hash(key) % self._capacity
        for _ in range(self._capacity):
            k = self._keys[index]
            if k is EMPTY:
                break
            if k is not TOMBSTONE and k == key:
                self._keys[index] = TOMBSTONE
                self._values[index] = None
                self._size -= 1
                return
            index = (index + 1) % self._capacity
        raise KeyError(key)
```

### Удаление узла из связного списка (перепривязка указателей)

```python
def linked_list_delete_first(lst: SinglyLinkedList) -> Any:
    return lst.delete_first()

def linked_list_delete_after(lst: SinglyLinkedList, node: ListNode) -> Any:
    return lst.delete_after(node)

def linked_list_delete_value(lst: SinglyLinkedList, value: Any) -> bool:
    return lst.delete_value(value)

def linked_list_delete_at(lst: SinglyLinkedList, index: int) -> Any:
    return lst.delete_at(index)

class ListNode:

    __slots__ = ('value', 'next')

    def __init__(self, value: Any, next_node: Optional['ListNode']=None) -> None:
        self.value = value
        self.next = next_node

    def __repr__(self) -> str:
        return f'ListNode({self.value!r})'

class SinglyLinkedList:

    def __init__(self, values: Iterable[Any]=()) -> None:
        self.head: Optional[ListNode] = None
        self.size = 0
        for value in values:
            self.insert_end(value)

    def delete_first(self) -> Any:
        if self.head is None:
            raise IndexError('список пуст')
        value = self.head.value
        self.head = self.head.next
        self.size -= 1
        return value

    def delete_after(self, node: ListNode) -> Any:
        target = node.next
        if target is None:
            raise ValueError('у узла нет следующего элемента')
        node.next = target.next
        self.size -= 1
        return target.value

    def delete_value(self, value: Any) -> bool:
        dummy = ListNode(None, self.head)
        prev: ListNode = dummy
        while prev.next is not None:
            if prev.next.value == value:
                prev.next = prev.next.next
                self.size -= 1
                self.head = dummy.next
                return True
            prev = prev.next
        return False

    def delete_at(self, index: int) -> Any:
        if index < 0:
            index += self.size
        if not 0 <= index < self.size:
            raise IndexError('индекс вне диапазона')
        if index == 0:
            return self.delete_first()
        prev = self.head
        for _ in range(index - 1):
            prev = prev.next
        return self.delete_after(prev)
```

### Извлечение из стека (Pop) и из очереди (Dequeue)

```python
def stack_pop(stack: list[Any]) -> Any:
    if not stack:
        raise IndexError('стек пуст')
    return stack.pop()

def queue_dequeue(queue: Queue | list[Any]) -> Any:
    if isinstance(queue, Queue):
        return queue.dequeue()
    if not queue:
        raise IndexError('очередь пуста')
    return queue.pop(0)

class Queue:

    def __init__(self, capacity: int=8) -> None:
        self._data: list[Any] = [None] * max(1, capacity)
        self._head = 0
        self._size = 0

    def dequeue(self) -> Any:
        if self._size == 0:
            raise IndexError('очередь пуста')
        value = self._data[self._head]
        self._data[self._head] = None
        self._head = (self._head + 1) % len(self._data)
        self._size -= 1
        return value
```

### Удаление из бинарного дерева поиска (удаление листа, узла с одним потомком, замена на преемника/предшественника при двух потомках)

```python
def bst_delete(root: Optional[TreeNode], key: Any) -> Optional[TreeNode]:
    if root is None:
        return None
    if key < root.key:
        root.left = bst_delete(root.left, key)
    elif key > root.key:
        root.right = bst_delete(root.right, key)
    else:
        if root.left is None:
            return root.right
        if root.right is None:
            return root.left
        successor = root.right
        while successor.left is not None:
            successor = successor.left
        root.key = successor.key
        root.right = bst_delete(root.right, successor.key)
    return root

def bst_delete_with_predecessor(root: Optional[TreeNode], key: Any) -> Optional[TreeNode]:
    if root is None:
        return None
    if key < root.key:
        root.left = bst_delete_with_predecessor(root.left, key)
    elif key > root.key:
        root.right = bst_delete_with_predecessor(root.right, key)
    else:
        if root.left is None:
            return root.right
        if root.right is None:
            return root.left
        predecessor = root.left
        while predecessor.right is not None:
            predecessor = predecessor.right
        root.key = predecessor.key
        root.left = bst_delete_with_predecessor(root.left, predecessor.key)
    return root

class TreeNode:

    __slots__ = ('key', 'left', 'right')

    def __init__(self, key: Any) -> None:
        self.key = key
        self.left: Optional['TreeNode'] = None
        self.right: Optional['TreeNode'] = None
```

### Балансирующее удаление в деревьях (АВЛ, красно-чёрные деревья, B-деревья)

```python
RED = 'R'

BLACK = 'B'

class AVLNode:

    __slots__ = ('key', 'left', 'right', 'height')

    def __init__(self, key: Any) -> None:
        self.key = key
        self.left: Optional['AVLNode'] = None
        self.right: Optional['AVLNode'] = None
        self.height = 1

class AVLTree:

    def __init__(self, values: Iterable[Any]=()) -> None:
        self.root: Optional[AVLNode] = None
        for value in values:
            self.insert(value)

    def delete(self, key: Any) -> None:
        self.root = _avl_delete(self.root, key)

class RBNode:

    __slots__ = ('key', 'color', 'left', 'right', 'parent')

    def __init__(self, key: Any, color: str) -> None:
        self.key = key
        self.color = color
        self.left: 'RBNode' = self
        self.right: 'RBNode' = self
        self.parent: 'RBNode' = self

class RedBlackTree:

    def __init__(self, values: Iterable[Any]=()) -> None:
        self.nil = RBNode(None, BLACK)
        self.root: RBNode = self.nil
        self.size = 0
        for value in values:
            self.insert(value)

    def find(self, key: Any) -> Optional[RBNode]:
        node = self.root
        while node is not self.nil:
            if key == node.key:
                return node
            node = node.left if key < node.key else node.right
        return None

    def _rotate_left(self, x: RBNode) -> None:
        y = x.right
        x.right = y.left
        if y.left is not self.nil:
            y.left.parent = x
        y.parent = x.parent
        if x.parent is self.nil:
            self.root = y
        elif x is x.parent.left:
            x.parent.left = y
        else:
            x.parent.right = y
        y.left = x
        x.parent = y

    def _rotate_right(self, y: RBNode) -> None:
        x = y.left
        y.left = x.right
        if x.right is not self.nil:
            x.right.parent = y
        x.parent = y.parent
        if y.parent is self.nil:
            self.root = x
        elif y is y.parent.right:
            y.parent.right = x
        else:
            y.parent.left = x
        x.right = y
        y.parent = x

    def _transplant(self, u: RBNode, v: RBNode) -> None:
        if u.parent is self.nil:
            self.root = v
        elif u is u.parent.left:
            u.parent.left = v
        else:
            u.parent.right = v
        v.parent = u.parent

    def _minimum(self, node: RBNode) -> RBNode:
        while node.left is not self.nil:
            node = node.left
        return node

    def delete(self, key: Any) -> bool:
        z = self.find(key)
        if z is None:
            return False
        self._delete_node(z)
        self.size -= 1
        return True

    def _delete_node(self, z: RBNode) -> None:
        y = z
        y_original_color = y.color
        if z.left is self.nil:
            x = z.right
            self._transplant(z, z.right)
        elif z.right is self.nil:
            x = z.left
            self._transplant(z, z.left)
        else:
            y = self._minimum(z.right)
            y_original_color = y.color
            x = y.right
            if y.parent is z:
                x.parent = y
            else:
                self._transplant(y, y.right)
                y.right = z.right
                y.right.parent = y
            self._transplant(z, y)
            y.left = z.left
            y.left.parent = y
            y.color = z.color
        if y_original_color == BLACK:
            self._delete_fixup(x)

    def _delete_fixup(self, x: RBNode) -> None:
        while x is not self.root and x.color == BLACK:
            if x is x.parent.left:
                sibling = x.parent.right
                if sibling.color == RED:
                    sibling.color = BLACK
                    x.parent.color = RED
                    self._rotate_left(x.parent)
                    sibling = x.parent.right
                if sibling.left.color == BLACK and sibling.right.color == BLACK:
                    sibling.color = RED
                    x = x.parent
                else:
                    if sibling.right.color == BLACK:
                        sibling.left.color = BLACK
                        sibling.color = RED
                        self._rotate_right(sibling)
                        sibling = x.parent.right
                    sibling.color = x.parent.color
                    x.parent.color = BLACK
                    sibling.right.color = BLACK
                    self._rotate_left(x.parent)
                    x = self.root
            else:
                sibling = x.parent.left
                if sibling.color == RED:
                    sibling.color = BLACK
                    x.parent.color = RED
                    self._rotate_right(x.parent)
                    sibling = x.parent.left
                if sibling.right.color == BLACK and sibling.left.color == BLACK:
                    sibling.color = RED
                    x = x.parent
                else:
                    if sibling.left.color == BLACK:
                        sibling.right.color = BLACK
                        sibling.color = RED
                        self._rotate_left(sibling)
                        sibling = x.parent.left
                    sibling.color = x.parent.color
                    x.parent.color = BLACK
                    sibling.left.color = BLACK
                    self._rotate_right(x.parent)
                    x = self.root
        x.color = BLACK

class BTreeNode:

    __slots__ = ('keys', 'children', 'leaf')

    def __init__(self, leaf: bool=True) -> None:
        self.keys: list[Any] = []
        self.children: list['BTreeNode'] = []
        self.leaf = leaf

class BTree:

    def __init__(self, t: int=2, values: Iterable[Any]=()) -> None:
        if t < 2:
            raise ValueError('минимальная степень t должна быть не меньше 2')
        self.t = t
        self.root = BTreeNode(leaf=True)
        self.size = 0
        for value in values:
            self.insert(value)

    def search(self, key: Any) -> bool:
        node = self.root
        while True:
            i = 0
            while i < len(node.keys) and key > node.keys[i]:
                i += 1
            if i < len(node.keys) and node.keys[i] == key:
                return True
            if node.leaf:
                return False
            node = node.children[i]

    def __contains__(self, key: Any) -> bool:
        return self.search(key)

    def inorder(self) -> list[Any]:
        result: list[Any] = []

        def walk(node: BTreeNode) -> None:
            for i, key in enumerate(node.keys):
                if not node.leaf:
                    walk(node.children[i])
                result.append(key)
            if not node.leaf:
                walk(node.children[-1])
        walk(self.root)
        return result

    def _split_child(self, parent: BTreeNode, index: int) -> None:
        t = self.t
        full = parent.children[index]
        right = BTreeNode(leaf=full.leaf)
        median = full.keys[t - 1]
        right.keys = full.keys[t:]
        full.keys = full.keys[:t - 1]
        if not full.leaf:
            right.children = full.children[t:]
            full.children = full.children[:t]
        parent.keys.insert(index, median)
        parent.children.insert(index + 1, right)

    def _insert_nonfull(self, node: BTreeNode, key: Any) -> None:
        i = len(node.keys) - 1
        if node.leaf:
            node.keys.append(None)
            while i >= 0 and key < node.keys[i]:
                node.keys[i + 1] = node.keys[i]
                i -= 1
            node.keys[i + 1] = key
            return
        while i >= 0 and key < node.keys[i]:
            i -= 1
        i += 1
        if len(node.children[i].keys) == 2 * self.t - 1:
            self._split_child(node, i)
            if key > node.keys[i]:
                i += 1
        self._insert_nonfull(node.children[i], key)

    def insert(self, key: Any) -> bool:
        if self.search(key):
            return False
        root = self.root
        if len(root.keys) == 2 * self.t - 1:
            new_root = BTreeNode(leaf=False)
            new_root.children.append(root)
            self._split_child(new_root, 0)
            self.root = new_root
            self._insert_nonfull(new_root, key)
        else:
            self._insert_nonfull(root, key)
        self.size += 1
        return True

    def _predecessor(self, node: BTreeNode) -> Any:
        while not node.leaf:
            node = node.children[-1]
        return node.keys[-1]

    def _successor(self, node: BTreeNode) -> Any:
        while not node.leaf:
            node = node.children[0]
        return node.keys[0]

    def _borrow_from_prev(self, parent: BTreeNode, index: int) -> None:
        child = parent.children[index]
        sibling = parent.children[index - 1]
        child.keys.insert(0, parent.keys[index - 1])
        parent.keys[index - 1] = sibling.keys.pop()
        if not sibling.leaf:
            child.children.insert(0, sibling.children.pop())

    def _borrow_from_next(self, parent: BTreeNode, index: int) -> None:
        child = parent.children[index]
        sibling = parent.children[index + 1]
        child.keys.append(parent.keys[index])
        parent.keys[index] = sibling.keys.pop(0)
        if not sibling.leaf:
            child.children.append(sibling.children.pop(0))

    def _merge(self, parent: BTreeNode, index: int) -> None:
        child = parent.children[index]
        sibling = parent.children[index + 1]
        child.keys.append(parent.keys.pop(index))
        child.keys.extend(sibling.keys)
        if not child.leaf:
            child.children.extend(sibling.children)
        parent.children.pop(index + 1)

    def _fill(self, parent: BTreeNode, index: int) -> None:
        t = self.t
        if index > 0 and len(parent.children[index - 1].keys) >= t:
            self._borrow_from_prev(parent, index)
        elif index < len(parent.children) - 1 and len(parent.children[index + 1].keys) >= t:
            self._borrow_from_next(parent, index)
        elif index < len(parent.children) - 1:
            self._merge(parent, index)
        else:
            self._merge(parent, index - 1)

    def _delete_from_internal(self, node: BTreeNode, index: int) -> bool:
        key = node.keys[index]
        t = self.t
        if len(node.children[index].keys) >= t:
            pred = self._predecessor(node.children[index])
            node.keys[index] = pred
            return self._delete(node.children[index], pred)
        if len(node.children[index + 1].keys) >= t:
            succ = self._successor(node.children[index + 1])
            node.keys[index] = succ
            return self._delete(node.children[index + 1], succ)
        self._merge(node, index)
        return self._delete(node.children[index], key)

    def _delete(self, node: BTreeNode, key: Any) -> bool:
        t = self.t
        i = 0
        while i < len(node.keys) and key > node.keys[i]:
            i += 1
        if i < len(node.keys) and node.keys[i] == key:
            if node.leaf:
                node.keys.pop(i)
                return True
            return self._delete_from_internal(node, i)
        if node.leaf:
            return False
        if len(node.children[i].keys) == t - 1:
            self._fill(node, i)
        if i < len(node.keys) and key > node.keys[i]:
            return self._delete(node.children[i + 1], key)
        return self._delete(node.children[i], key)

    def delete(self, key: Any) -> bool:
        if not self._delete(self.root, key):
            return False
        self.size -= 1
        if not self.root.leaf and (not self.root.keys):
            self.root = self.root.children[0]
        return True

    def is_valid(self) -> bool:
        t = self.t
        depths: set[int] = set()

        def check(node: BTreeNode, depth: int, is_root: bool) -> tuple[bool, int]:
            nkeys = len(node.keys)
            if is_root:
                if nkeys > 2 * t - 1:
                    return (False, 0)
            elif not t - 1 <= nkeys <= 2 * t - 1:
                return (False, 0)
            for i in range(1, nkeys):
                if node.keys[i - 1] >= node.keys[i]:
                    return (False, 0)
            if node.leaf:
                depths.add(depth)
                return (True, nkeys)
            if len(node.children) != nkeys + 1:
                return (False, 0)
            total = nkeys
            for child in node.children:
                ok, count = check(child, depth + 1, False)
                if not ok:
                    return (False, 0)
                total += count
            return (True, total)
        ok, total = check(self.root, 0, True)
        if not ok or len(depths) > 1:
            return False
        return total == self.size

def _avl_h(node: Optional[AVLNode]) -> int:
    return node.height if node is not None else 0

def _avl_update(node: AVLNode) -> None:
    node.height = 1 + max(_avl_h(node.left), _avl_h(node.right))

def _avl_balance(node: Optional[AVLNode]) -> int:
    return _avl_h(node.left) - _avl_h(node.right) if node is not None else 0

def _rotate_right(y: AVLNode) -> AVLNode:
    x = y.left
    y.left = x.right
    x.right = y
    _avl_update(y)
    _avl_update(x)
    return x

def _rotate_left(x: AVLNode) -> AVLNode:
    y = x.right
    x.right = y.left
    y.left = x
    _avl_update(x)
    _avl_update(y)
    return y

def _avl_delete(node: Optional[AVLNode], key: Any) -> Optional[AVLNode]:
    if node is None:
        return None
    if key < node.key:
        node.left = _avl_delete(node.left, key)
    elif key > node.key:
        node.right = _avl_delete(node.right, key)
    else:
        if node.left is None:
            return node.right
        if node.right is None:
            return node.left
        successor = node.right
        while successor.left is not None:
            successor = successor.left
        node.key = successor.key
        node.right = _avl_delete(node.right, successor.key)
    _avl_update(node)
    balance = _avl_balance(node)
    if balance > 1:
        if _avl_balance(node.left) < 0:
            node.left = _rotate_left(node.left)
        return _rotate_right(node)
    if balance < -1:
        if _avl_balance(node.right) > 0:
            node.right = _rotate_right(node.right)
        return _rotate_left(node)
    return node

def avl_delete(tree: AVLTree, key: Any) -> None:
    tree.delete(key)

def red_black_delete(tree: RedBlackTree, key: Any) -> bool:
    return tree.delete(key)

def btree_delete(tree: BTree, key: Any) -> bool:
    return tree.delete(key)
```

### Просеивание вниз при удалении корня из двоичной кучи (Sift-Down / Heapify-Down)

```python
def sift_down(heap: list[Any], index: int, size: Optional[int]=None) -> None:
    if size is None:
        size = len(heap)
    while True:
        left = 2 * index + 1
        right = left + 1
        smallest = index
        if left < size and heap[left] < heap[smallest]:
            smallest = left
        if right < size and heap[right] < heap[smallest]:
            smallest = right
        if smallest == index:
            break
        heap[index], heap[smallest] = (heap[smallest], heap[index])
        index = smallest

def heap_pop(heap: list[Any]) -> Any:
    if not heap:
        raise IndexError('куча пуста')
    root = heap[0]
    last = heap.pop()
    if heap:
        heap[0] = last
        sift_down(heap, 0)
    return root
```

### Сборка мусора / уплотнение памяти (Mark-and-Sweep, Compaction)

```python
def mark_and_sweep(objects: dict[int, Iterable[int]], roots: Iterable[int]) -> tuple[set[int], set[int]]:
    reachable: set[int] = set()
    stack = list(roots)
    while stack:
        obj = stack.pop()
        if obj in reachable or obj not in objects:
            continue
        reachable.add(obj)
        stack.extend(objects[obj])
    alive = set(objects)
    collected = alive - reachable
    return (reachable, collected)

def compact(slots: list[Any]) -> list[Any]:
    write = 0
    for read in range(len(slots)):
        value = slots[read]
        if value is not TOMBSTONE and value is not None:
            slots[write] = value
            write += 1
    for i in range(write, len(slots)):
        slots[i] = None
    return slots[:write]
```
