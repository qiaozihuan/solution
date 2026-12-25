# 模拟退火题解

这是一道关于随机化算法的题目，数据已保证无误：[投资](https://www.luogu.com.cn/problem/U661588)  
更好的阅读体验：[链接](https://www.cnblogs.com/yaoyunxiao/articles/19680303)

## 题意简述
给定平面上的 $n$ 个点，求用两条平行直线夹住所有点时，这两条直线的最小距离。

## 90 分做法：凸包 + 模拟退火

首先注意到最远的点一定出现在凸包上。因此，可以先求出所有点的凸包，这样后续计算只需要考虑凸包上的顶点，大大减少了计算量。如果所有点共线（凸包大小 $\le 2$），答案显然为 $0.00$。

接下来，问题转化为：寻找一个方向 $\theta$，使得凸包上所有点在该方向的法向量上的投影的极差（最大值减最小值）的一半最小。设直线法向量为 $(\cos\theta,\sin\theta)$，对于给定 $\theta$，计算每个点的投影 $v_i = x_i\cos\theta + y_i\sin\theta$，则最大距离为 $\frac{1}{2}(\max v_i - \min v_i)$。我们的目标就是最小化这个值。

**模拟退火设计**：
- 状态：角度 $\theta \in [0,\pi)$（因为直线方向旋转 $\pi$ 后法向量反向，投影极差相同，所以搜索空间可以压缩到 $[0,\pi)$）。
- 能量函数：$E(\theta) = \frac{1}{2}(\max v_i - \min v_i)$。
- 初始温度 $T = 1.0$，降温系数 $0.995$，最低温度 $10^{-8}$。
- 在每一轮，从当前角度 $\theta$ 随机生成一个新角度 $\theta' = \theta + \text{步长} \times (\text{rand}()-0.5)$，其中步长与当前温度 $T$ 成正比（$2T$）。若 $\theta'$ 超出 $[0,\pi)$，则通过加减 $\pi$ 折回。

需要卡时限运行。

### 代码见附录 1

## 100 分做法：模拟退火 + 局部搜索

朴素的模拟退火可能无法通过全部数据，因此引入局部搜索优化。经典思路是随机化结合局部搜索，能够有效提高正确率。

**改进思路**：
- 先执行一次完整的模拟退火（同代码 1），记录得到的最优值 $\text{best}$ 和对应角度 $\theta_{\text{best}}$。
- 检查剩余时间是否大于 $0.05$ 秒，如果是，则额外进行多次尝试：
  1. 随机生成几个初始角度（代码中尝试 $5$ 次）。
  2. 如果该随机角度的能量比当前全局最优还小，则以此角度为起点，运行一个局部搜索过程。
- **步长自适应**：从一个较大步长（如 $0.01$）开始，尝试向正负两个方向移动。如果某个方向能使能量下降，就更新并继续；否则将步长减半，重复直到步长小于阈值或时间用完。这种贪婪的局部下降可以快速收敛到附近的极小值点。

该做法并不能保证 100% 通过，但实际测试中通过概率较高（不低于 50%）。

### 代码见附录 2

## 附录1

```cpp
#include <bits/stdc++.h>
using namespace std;

const double PI = acos(-1.0);
const double EPS = 1e-9;

struct Point {
    double x, y;
    Point(double x = 0, double y = 0) : x(x), y(y) {}
    bool operator<(const Point &p) const { return x < p.x || (x == p.x && y < p.y); }
    Point operator-(const Point &p) const { return Point(x - p.x, y - p.y); }
    double cross(const Point &p) const { return x * p.y - y * p.x; }
};

int n;
vector<Point> pts;
vector<Point> hull;

void chull() {
    sort(pts.begin(), pts.end());
    vector<Point> lower, upper;
    for (int i = 0; i < n; ++i) {
        while (lower.size() >= 2 && (lower[lower.size()-1] - lower[lower.size()-2]).cross(pts[i] - lower[lower.size()-1]) <= 0)
            lower.pop_back();
        lower.push_back(pts[i]);
    }
    for (int i = n-1; i >= 0; --i) {
        while (upper.size() >= 2 && (upper[upper.size()-1] - upper[upper.size()-2]).cross(pts[i] - upper[upper.size()-1]) <= 0)
            upper.pop_back();
        upper.push_back(pts[i]);
    }
    lower.pop_back(); upper.pop_back();
    hull = lower;
    hull.insert(hull.end(), upper.begin(), upper.end());
}

double eval(double theta) {
    double c = cos(theta), s = sin(theta);
    double maxv = -1e30, minv = 1e30;
    for (const Point &p : hull) {
        double v = p.x * c + p.y * s;
        if (v > maxv) maxv = v;
        if (v < minv) minv = v;
    }
    return 0.5 * (maxv - minv);
}

double simann() {
    chrono::high_resolution_clock::time_point stime = chrono::high_resolution_clock::now();
    const double T_LIM = 0.95;
    
    double c_theta = ((double)rand() / RAND_MAX) * PI;
    double c_w = eval(c_theta);
    
    double b_theta = c_theta;
    double b_w = c_w;
    
    double T = 1.0;
    double T_min = 1e-8;
    double c_rate = 0.995;
    
    int iter = 0;
    
    while (true) {
        chrono::high_resolution_clock::time_point now = chrono::high_resolution_clock::now();
        chrono::duration<double> elap = now - stime;
        
        if (elap.count() >= T_LIM) {
            return b_w;
        }
        
        double rem = T_LIM - elap.count();
        double prog = elap.count() / T_LIM;
        
        double stp_sz = T * 2.0;
        double n_theta = c_theta + (stp_sz * ((double)rand() / RAND_MAX - 0.5));
        
        if (n_theta < 0) n_theta += PI;
        if (n_theta > PI) n_theta -= PI;
        
        double n_w = eval(n_theta);
        
        if (n_w < c_w) {
            c_theta = n_theta;
            c_w = n_w;
            
            if (c_w < b_w) {
                b_theta = c_theta;
                b_w = c_w;
            }
        } else {
            double delta = n_w - c_w;
            double acc_prob = exp(-delta / T);
            
            if ((double)rand() / RAND_MAX < acc_prob) {
                c_theta = n_theta;
                c_w = n_w;
            }
        }
        
        T *= c_rate;
        
        if (T < T_min && elap.count() < T_LIM * 0.8) {
            T = 0.1;
        }
        
        iter++;
        
        if (iter % 1000 == 0) {
            now = chrono::high_resolution_clock::now();
            elap = now - stime;
        }
    }
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(0);
    
    srand(time(NULL));

    cin >> n;
    pts.resize(n);
    for (int i = 0; i < n; ++i) {
        cin >> pts[i].x >> pts[i].y;
    }

    chull();

    bool colin = true;
    for (size_t i = 2; i < hull.size(); ++i) {
        if (fabs((hull[i] - hull[0]).cross(hull[1] - hull[0])) > EPS) {
            colin = false;
            break;
        }
    }
    if (colin || hull.size() <= 2) {
        cout << "0.00" << endl;
        return 0;
    }

    double b_w = simann();

    cout << fixed << setprecision(2) << b_w << endl;

    return 0;
}
```

## 附录2

```cpp
#include <bits/stdc++.h>
using namespace std;

const double PI = acos(-1.0);
const double EPS = 1e-9;

struct Point {
    double x, y;
    Point(double x = 0, double y = 0) : x(x), y(y) {}
    bool operator<(const Point &p) const { return x < p.x || (x == p.x && y < p.y); }
    Point operator-(const Point &p) const { return Point(x - p.x, y - p.y); }
    double cross(const Point &p) const { return x * p.y - y * p.x; }
};

int n;
vector<Point> pts;
vector<Point> hull;

void chull() {
    sort(pts.begin(), pts.end());
    vector<Point> lower, upper;
    for (int i = 0; i < n; ++i) {
        while (lower.size() >= 2 && (lower[lower.size()-1] - lower[lower.size()-2]).cross(pts[i] - lower[lower.size()-1]) <= 0)
            lower.pop_back();
        lower.push_back(pts[i]);
    }
    for (int i = n-1; i >= 0; --i) {
        while (upper.size() >= 2 && (upper[upper.size()-1] - upper[upper.size()-2]).cross(pts[i] - upper[upper.size()-1]) <= 0)
            upper.pop_back();
        upper.push_back(pts[i]);
    }
    lower.pop_back(); upper.pop_back();
    hull = lower;
    hull.insert(hull.end(), upper.begin(), upper.end());
}

double eval(double theta) {
    double c = cos(theta), s = sin(theta);
    double maxv = -1e30, minv = 1e30;
    for (const Point &p : hull) {
        double v = p.x * c + p.y * s;
        if (v > maxv) maxv = v;
        if (v < minv) minv = v;
    }
    return 0.5 * (maxv - minv);
}

double simann() {
    auto stime = chrono::high_resolution_clock::now();
    const double T_LIM = 0.95;
    
    double c_theta = ((double)rand() / RAND_MAX) * PI;
    double c_w = eval(c_theta);
    
    double b_theta = c_theta;
    double b_w = c_w;
    
    double T = 1.0;
    double T_min = 1e-8;
    double c_rate = 0.995;
    
    int iter = 0;
    
    while (true) {
        auto ctime = chrono::high_resolution_clock::now();
        chrono::duration<double> elap = ctime - stime;
        
        if (elap.count() >= T_LIM) {
            return b_w;
        }
        
        double rem = T_LIM - elap.count();
        double prog = elap.count() / T_LIM;
        
        double stp_sz = T * 2.0;
        double n_theta = c_theta + (stp_sz * ((double)rand() / RAND_MAX - 0.5));
        
        if (n_theta < 0) n_theta += PI;
        if (n_theta > PI) n_theta -= PI;
        
        double n_w = eval(n_theta);
        
        if (n_w < c_w) {
            c_theta = n_theta;
            c_w = n_w;
            
            if (c_w < b_w) {
                b_theta = c_theta;
                b_w = c_w;
            }
        } else {
            double delta = n_w - c_w;
            double acc_prob = exp(-delta / T);
            
            if ((double)rand() / RAND_MAX < acc_prob) {
                c_theta = n_theta;
                c_w = n_w;
            }
        }
        
        T *= c_rate;
        
        if (T < T_min && elap.count() < T_LIM * 0.8) {
            T = 0.1;
        }
        
        iter++;
        
        if (iter % 1000 == 0) {
            ctime = chrono::high_resolution_clock::now();
            elap = ctime - stime;
        }
    }
}

double lsearch(double i_theta, double i_w, double t_lim) {
    auto stime = chrono::high_resolution_clock::now();
    
    double b_theta = i_theta;
    double b_w = i_w;
    
    double step = 0.01;
    
    while (true) {
        auto ctime = chrono::high_resolution_clock::now();
        chrono::duration<double> elap = ctime - stime;
        
        if (elap.count() >= t_lim) {
            break;
        }
        
        bool imp = false;
        
        for (int dir = -1; dir <= 1; dir += 2) {
            double n_theta = b_theta + dir * step;
            
            if (n_theta < 0) n_theta += PI;
            if (n_theta > PI) n_theta -= PI;
            
            double n_w = eval(n_theta);
            
            if (n_w < b_w) {
                b_w = n_w;
                b_theta = n_theta;
                imp = true;
                break;
            }
        }
        
        if (!imp) {
            step *= 0.5;
        }
        
        if (step < 1e-6) {
            break;
        }
    }
    
    return b_w;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(0);
    
    srand(time(NULL));

    cin >> n;
    pts.resize(n);
    for (int i = 0; i < n; ++i) {
        cin >> pts[i].x >> pts[i].y;
    }

    chull();

    bool colin = true;
    for (size_t i = 2; i < hull.size(); ++i) {
        if (fabs((hull[i] - hull[0]).cross(hull[1] - hull[0])) > EPS) {
            colin = false;
            break;
        }
    }
    if (colin || hull.size() <= 2) {
        cout << "0.00" << endl;
        return 0;
    }

    auto pstart = chrono::high_resolution_clock::now();
    const double TLIM = 0.95;
    
    double b_w = simann();
    
    auto ctime = chrono::high_resolution_clock::now();
    chrono::duration<double> elap = ctime - pstart;
    double rem = TLIM - elap.count();
    
    if (rem > 0.05) {
        double fbw = b_w;
        
        for (int att = 0; att < 5; att++) {
            if (elap.count() >= TLIM) break;
            
            double t_theta = ((double)rand() / RAND_MAX) * PI;
            double t_w = eval(t_theta);
            
            if (t_w < fbw) {
                fbw = t_w;
                
                rem = TLIM - elap.count();
                if (rem > 0.02) {
                    double r_w = lsearch(t_theta, t_w, rem * 0.8);
                    if (r_w < fbw) {
                        fbw = r_w;
                    }
                }
            }
            
            ctime = chrono::high_resolution_clock::now();
            elap = ctime - pstart;
        }
        
        b_w = fbw;
    }

    cout << fixed << setprecision(2) << b_w << endl;

    return 0;
}
```
