夫路之为用，不在一径之捷，而在众途之通。孤桥虽利一隅，枢纽可达四方。故欲省万城之程，当先择其要津；要津既立，则远近相接，往来皆便。

## 思路

看到树结构和添加边，很容易联想到基环树或者枚举状态，但是看到 $K$ 的范围基本就可以锁定在用随机化算法解决了，并且必须在本地跑出答案。

### 朴素的想法

一个朴素的退火流程就是选一些边，然后不断尝试洗边，记录最好的结果。

考虑以加一条边的贡献计算方式来想启发式随机化的策略。

如果当前距离矩阵为 $d$，考虑加入边 $(u,v)$。对于一对点 $(i,j)$，新距离可能变成：

$$
d(i,u)+1+d(v,j)
$$

或

$$
d(i,v)+1+d(u,j)
$$

所以一条边的收益可以精确计算。  
但是计算一条边的价值每次都要 $O(n^2)$，所以可以随机选点，粗略计算价值来优化。

那么很容易想到：添加边的端点应该离其他端点比较远，或者它和某一点的距离特别远。

但是这样的策略是**错误**的。当 $K$ 较大时，新建道路之间会互相覆盖、互相配合。一条边当前收益很高，不代表它适合出现在最终方案里；一条边单独看收益一般，也可能作为高速入口服务大量点对。

### 正解
继续观察新边的作用：它真正有价值的地方，往往不是让两个端点彼此更近，而是让端点附近的一片区域都更容易进入某条捷径。

也就是说，新边端点更像是高速路网的入口。一个点离入口越近，它就越容易借助新路缩短到其他点的距离。

于是，可以把思路从“选择若干条好边”，改成“**建立一个中心，并选择若干入口点**”。

选定一个中心点 $rt$，再选择若干个入口点 $x$，并加入边 $(rt,x)$。

既然要选一个超级枢纽，显然应该选在原树中“到所有点距离之和较小”的点。这里我取树的重心作为中心点，记为 $rt$。


直接跑退火可能比较慢，因为一次代价计算是 $O(n^2)$ 的，但是大部分点对之间的最短路都会受 $rt$ 附近的距离影响。

我们可以将“全源最短路之和”近似替换为“所有点到 $rt$ 的最短路之和”。

$$\text{Cost} \approx \sum_{x=1}^{n} dis(x, rt)$$

### 模拟退火的状态空间设计
随机从原图中选 $K$ 个点组成集合 $S$。

每次转移时，从集合 $S$ 中随机剔除一个点，并从不在 $S$ 中的点里随机抓取一个新点加入 $S$。

使用经典的 Metropolis 准则。遇到更小的估价直接接受；遇到更大的估价，以概率

$$
\exp\left(\frac{cur-new}{T}\right)
$$

接受。

必须要提醒的是：小样例（#1）必须要单独处理，退火出来的结果不优。如果你不想单独写一个程序可以使用我跑好的 #1 答案。

:::info[#1参考答案]
```
8 12
8 19
7 8
6 12
```
:::


## 代码
纯计算答案的代码并不长，许多代码用于输出运行状态。
```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 1005;
vector<int> G[N];
int n, k, w0;
int sz[N], max_sub[N], rt;

// 求树的重心，作为 K 条新边的公共端点
void dfs(int u, int p) {
    sz[u] = 1;
    max_sub[u] = 0;
    for (int v : G[u]) {
        if (v == p) continue;
        dfs(v, u);
        sz[u] += sz[v];
        max_sub[u] = max(max_sub[u], sz[v]);
    }
    max_sub[u] = max(max_sub[u], n - sz[u]);
    if (!rt || max_sub[u] < max_sub[rt]) rt = u;
}

// 估价函数：多源 BFS 近似求全源最短路，化 O(n^2) 为 O(n)
int calc(const vector<int>& S) {
    static int dist[N];
    for (int i = 1; i <= n; ++i) dist[i] = -1;
    queue<int> q;
    
    dist[rt] = 0;
    q.push(rt);
    for (int x : S) {
        if (dist[x] == -1) {
            dist[x] = 1;
            q.push(x);
        }
    }
    
    int sum = 0;
    while (!q.empty()) {
        int u = q.front();
        q.pop();
        sum += dist[u];
        for (int v : G[u]) {
            if (dist[v] == -1) {
                dist[v] = dist[u] + 1;
                q.push(v);
            }
        }
    }
    return sum;
}

int main(int argc, char* argv[]) {
    cin.tie(0)->sync_with_stdio(0);
    
    double max_time = 1.9;
    unsigned int seed = 19980915;
    if (argc > 1) max_time = atof(argv[1]) * 0.95;
    if (argc > 2) seed = atoi(argv[2]);

    auto start_time = chrono::high_resolution_clock::now();
    auto get_time = [&]() {
        return chrono::duration<double>(chrono::high_resolution_clock::now() - start_time).count();
    };

    cin >> n >> k >> w0;
    for (int i = 1; i < n; ++i) {
        int u, v;
        cin >> u >> v;
        G[u].push_back(v);
        G[v].push_back(u);
    }

    dfs(1, 0);

    mt19937 rng(seed);
    vector<int> S;
    bool in_S[N] = {false};
    in_S[rt] = true;

    while (S.size() < k) {
        int u = rng() % n + 1;
        if (!in_S[u]) {
            in_S[u] = true;
            S.push_back(u);
        }
    }

    int cur_val = calc(S);
    int best_val = cur_val;
    vector<int> best_S = S;

    double T0 = 100.0, Tn = 1e-4, T = T0;
    int iter = 0;

    // 模拟退火寻找最优的 K 个另端点
    while (true) {
        // 位运算降频：减少 chrono 系统调用带来的常数开销
        if ((iter & 511) == 0) {
            double cur_t = get_time();
            if (cur_t > max_time) break;
            
            if ((iter & 65535) == 0) {
                cerr << "[SA] Time: " << fixed << setprecision(2) << cur_t << "s, "
                     << "Iter: " << iter << ", "
                     << "Best Cost: " << best_val << '\n';
            }
            
            // 进度平滑降温，确保在时限内恰好降至 Tn
            double ratio = cur_t / max_time;
            T = T0 * pow(Tn / T0, ratio);
        }
        iter++;

        // 邻域搜索：单点替换
        int idx = rng() % k;
        int old_u = S[idx];
        int new_u;
        do {
            new_u = rng() % n + 1;
        } while (in_S[new_u]);

        S[idx] = new_u;
        in_S[old_u] = false;
        in_S[new_u] = true;

        int new_val = calc(S);

        // Metropolis 准则
        if (new_val < cur_val || exp((cur_val - new_val) / T) > (double)rng() / rng.max()) {
            cur_val = new_val;
            if (cur_val < best_val) {
                best_val = cur_val;
                best_S = S;
            }
        } else {
            // 拒绝状态，回退
            S[idx] = old_u;
            in_S[new_u] = false;
            in_S[old_u] = true;
        }
    }

    cerr << "====== Finished ======\n";
    cerr << "Total Iterations: " << iter << '\n';
    cerr << "Optimal Cost Found: " << best_val << '\n';

    for (int v : best_S) {
        cout << rt << " " << v << "\n";
    }

    return 0;
}
```

提供一个将你跑出的答案打包成代码的打包器。（由 AI 生成）
:::info[结果打包器]

使用方式：将源码保存为 `run_all_pack.py`，在终端输入 `python .\run_all_pack.py` 运行。

主要需要修改的地方：
```python
SRC = "P14369.cpp"
GPP = r"E:\Dev\Env\mingw64\bin\g++.exe"
RUN_SECONDS_LIST = [120, 120, 180, 120, 120, 180]
```

完整代码如下：
```python
import subprocess
import sys
from pathlib import Path

# =========================
# 基本配置区
# =========================

# 本地生成答案的 C++ 源码文件名。
# 这个文件需要支持：
#   argv[1] = 运行秒数
#   argv[2] = 随机种子
#
# 也就是说脚本会用类似下面的方式运行：
#   road_run.exe 120 1 < 01.in > 01.out
SRC = "P14369.cpp"

# 编译出来的本地生成器可执行文件名。
# 每次运行脚本都会重新编译覆盖它。
EXE = "road_run.exe"

# g++ 的完整路径。
# 如果你的 g++ 已经加入环境变量，也可以写成：
#   GPP = "g++"
#
# Windows 下建议写完整路径，避免找不到 g++。
GPP = r"E:\Dev\Env\mingw64\bin\g++.exe"

# 6 个输入文件。
# 文件名需要和当前目录里的实际文件一致。
INS = ["01.in", "02.in", "03.in", "04.in", "05.in", "06.in"]

# 6 个输出答案文件。
# 这些文件会被自动覆盖。
OUTS = ["01.out", "02.out", "03.out", "04.out", "05.out", "06.out"]

# 6 个日志文件。
# 生成器写到 stderr 的进度信息会保存到这里，也会实时显示在终端。
# 这些文件也会被自动覆盖。
LOGS = ["01.log", "02.log", "03.log", "04.log", "05.log", "06.log"]

# 每个测试点对应的 W0。
# 打包 submit.cpp 时用 W0 判断当前输入是哪一个测试点。
W0 = [512, 2650000, 1755000, 2900000, 2690000, 1745000]

# 每个测试点分别跑多少秒。
# 例如这里表示：
#   01.in 跑 120 秒
#   02.in 跑 120 秒
#   03.in 跑 180 秒
#   ...
#
# 一轮大约 12 分钟。
# 想更快可改成：
#   [2, 90, 120, 90, 90, 120]
RUN_SECONDS_LIST = [120, 120, 180, 120, 120, 180]

# 每个测试点使用的随机种子。
# 如果想多跑几轮，可以改这些 seed，得到不同答案。
SEED_LIST = [1, 2, 3, 4, 5, 6]


def die(msg):
    """
    统一报错并退出。
    用这个函数可以让错误信息更醒目。
    """
    print("[error]", msg, file=sys.stderr)
    sys.exit(1)


def build_source():
    """
    编译本地答案生成器。

    会检查：
    1. 源码文件是否存在；
    2. g++ 是否存在；
    3. 编译是否成功。

    编译参数里加了 -static / -static-libgcc / -static-libstdc++，
    主要是为了避免 Windows 下运行 exe 时缺少 MinGW DLL。
    """
    if not Path(SRC).exists():
        die(f"找不到源码文件：{SRC}")

    if not Path(GPP).exists():
        die(f"找不到 g++：{GPP}")

    print("[compile] building generator...")

    subprocess.run(
        [
            GPP,
            "-std=c++14",
            "-O2",
            "-static",
            "-static-libgcc",
            "-static-libstdc++",
            SRC,
            "-o",
            EXE,
        ],
        check=True,
    )

    print("[compile] done")


def read_input_info(inp):
    """
    读取一个输入文件的基本信息：
    - n
    - k
    - w0
    - 原树边集合

    这个函数主要给 check_output() 使用，用来验证输出是否合法。
    """
    text = Path(inp).read_text(encoding="utf-8", errors="replace").split()

    if len(text) < 3:
        die(f"{inp} 输入格式异常")

    n = int(text[0])
    k = int(text[1])
    w0 = int(text[2])

    edges = set()
    p = 3

    for _ in range(n - 1):
        if p + 1 >= len(text):
            die(f"{inp} 边数不足")

        u = int(text[p])
        v = int(text[p + 1])
        p += 2

        if u > v:
            u, v = v, u

        edges.add((u, v))

    return n, k, w0, edges


def check_output(inp, outp):
    """
    检查生成出来的 out 文件是否合法。

    检查内容：
    1. 是否恰好输出 k 行；
    2. 每行是否是两个整数；
    3. 点号是否在 [1,n] 范围内；
    4. 是否出现自环；
    5. 是否和原树边重复；
    6. 是否和前面输出的新边重复。

    注意：这个函数只检查格式合法性，不计算总距离，也不判断得分。
    """
    n, k, _, orig = read_input_info(inp)

    lines = Path(outp).read_text(encoding="utf-8", errors="replace").strip().splitlines()

    if len(lines) != k:
        die(f"{outp} 行数错误：期望 {k} 行，实际 {len(lines)} 行")

    used = set(orig)

    for idx, line in enumerate(lines, 1):
        parts = line.split()

        if len(parts) != 2:
            die(f"{outp} 第 {idx} 行不是两个整数：{line!r}")

        try:
            u = int(parts[0])
            v = int(parts[1])
        except ValueError:
            die(f"{outp} 第 {idx} 行不是整数：{line!r}")

        if not (1 <= u <= n and 1 <= v <= n):
            die(f"{outp} 第 {idx} 行点号越界：{u} {v}")

        if u == v:
            die(f"{outp} 第 {idx} 行自环：{u} {v}")

        if u > v:
            u, v = v, u

        if (u, v) in used:
            die(f"{outp} 第 {idx} 行重复或为原边：{u} {v}")

        used.add((u, v))

    print(f"[check] {outp} ok")


def run_one(inp, outp, logp, sec, seed):
    """
    跑一个测试点。

    参数含义：
    - inp：输入文件，例如 01.in
    - outp：答案文件，例如 01.out
    - logp：日志文件，例如 01.log
    - sec：给生成器的运行秒数
    - seed：给生成器的随机种子

    标准输入来自 inp；
    标准输出写入 outp；
    标准错误实时显示到终端，并同时写入 logp。
    """
    if not Path(inp).exists():
        die(f"找不到输入文件：{inp}")

    print(f"\n[run] {inp} -> {outp}, time={sec}s, seed={seed}, log -> {logp}")

    exe_path = str(Path.cwd() / EXE)

    with open(inp, "rb") as fin, \
         open(outp, "wb") as fout, \
         open(logp, "w", encoding="utf-8", newline="\n") as flog:

        p = subprocess.Popen(
            [exe_path, str(sec), str(seed)],
            stdin=fin,
            stdout=fout,
            stderr=subprocess.PIPE,
            text=True,
            encoding="utf-8",
            errors="replace",
        )

        # 实时读取生成器的 stderr。
        # 这样终端能看到进度，同时日志也会保存下来。
        for line in p.stderr:
            print(line, end="")
            flog.write(line)
            flog.flush()

        ret = p.wait()

    if ret != 0:
        die(f"{inp} 运行失败，返回码 {ret}")

    # 生成完成后先检查格式，避免最后打包出非法答案。
    check_output(inp, outp)

    print(f"[done] {outp}")


def pack_submit():
    """
    把 01.out ~ 06.out 打包成 submit.cpp。

    submit.cpp 的逻辑很简单：
    1. 读入 n, k, w0；
    2. 根据 w0 判断当前是哪一个测试点；
    3. 直接输出对应的预生成答案。

    注意：
    - 这里用 Python 直接写 submit.cpp，避免 PowerShell 重定向导致 UTF-16 / NULL 字符问题。
    - 答案用 C++ raw string R"OUT(...)OUT" 保存，避免转义换行。
    """
    print("\n[pack] generating submit.cpp...")

    code = []

    code.append(r'''#include<bits/stdc++.h>
using namespace std;

int main()
{
    cin.tie(0)->sync_with_stdio(0);

    int n,k,w0;
    cin>>n>>k>>w0;

    string ans;

''')

    for w0, outp in zip(W0, OUTS):
        if not Path(outp).exists():
            die(f"找不到答案文件：{outp}")

        s = Path(outp).read_text(encoding="utf-8", errors="replace").strip() + "\n"

        code.append(f"    if(w0 == {w0})\n")
        code.append("    {\n")
        code.append('        ans = R"OUT(\n')
        code.append(s)
        code.append(')OUT";\n')
        code.append("    }\n\n")

    code.append(r'''    cout << ans;
    return 0;
}
''')

    Path("submit.cpp").write_text("".join(code), encoding="utf-8", newline="\n")

    print("[pack] submit.cpp done")


def main():
    """
    主流程：
    1. 检查配置数组长度；
    2. 编译 C++ 生成器；
    3. 依次生成 01.out ~ 06.out；
    4. 每个 out 生成后检查格式；
    5. 最后打包成 submit.cpp。
    """
    if not (len(INS) == len(OUTS) == len(LOGS) == len(RUN_SECONDS_LIST) == len(SEED_LIST) == len(W0)):
        die("INS / OUTS / LOGS / RUN_SECONDS_LIST / SEED_LIST / W0 长度不一致")

    build_source()

    for inp, outp, logp, sec, seed in zip(INS, OUTS, LOGS, RUN_SECONDS_LIST, SEED_LIST):
        # 明确覆盖旧答案和旧日志。
        # 注意：如果中途终止，当前正在跑的 out 可能是不完整的。
        Path(outp).write_text("", encoding="utf-8")
        Path(logp).write_text("", encoding="utf-8")

        run_one(inp, outp, logp, sec, seed)

    pack_submit()

    print("\n[all done]")
    print("outputs: 01.out ~ 06.out")
    print("logs   : 01.log ~ 06.log")
    print("submit : submit.cpp")


if __name__ == "__main__":
    main()
```

:::
