第一次在赛场上解决计算几何问题，也是我第一次遇到和解决计算几何问题。  
细节挺多的，但是思路不难想，就当是练练手。
## 思路
简单画一下草图就能发现一个性质：一个灯能照到的边，一定是连续的。  
因此，这题转化成了“区间覆盖问题”：在一个环形区间内，选出最少的区间，覆盖完整个环。  
环上问题一般的思路便是“断环为链”，然后就变成了一道简单的贪心题。  
不过，难点主要有两个：
- 怎么计算“一盏灯”能照多少边？
- 如何判断环被覆盖完？

一个个解决。
### 计算区间
因为题目中，多边形的端点按逆时针给出，所以依次连接可以得到一个向量环。  
那么，我们画出图像，得到了：按照向量的方向，如果点在它的右侧，那么就能被这个点照到。  
见下图（箭头画的不太好）：
```
    C <---- B
    |       ^
    |       |    *
    v       |
    D ----> A
```
其中星号是一盏灯。那么，最右边的这条边 $A\rarr B$ 是唯一一个能被照到的。其它的，由于点在它们的左侧，因此不会被照到。  
这里介绍一个叫“叉乘”的东西。  
对于二维的向量，叉乘的定义是：
$$
U\times V = (U_{x}V_{y})-(U_{y}V_{x})
$$
- $U\times V =0$：说明 $U,V$ 共线；
- $U\times V \lt 0$：说明 $U$ 顺时针能转到 $V$；
- $U\times V \gt 0$：说明 $U$ 逆时针能转到 $V$。

于是，利用叉乘，对于一条边 $A \rarr B$，以及一个点 $P$，如果有：
$$
(B-A) \times (P-A) \lt 0
$$
则点在向量右侧。这里的 $B-A$ 其实是从 $A$ 指向 $B$ 的向量，$P-A$ 同理，是 $A$ 到 $P$ 的向量。在这个方向下，显然等同于“点 $P$ 在 $AB$ 右侧”。  
顺便说一句，这个值 $=0$ 表示 $P$ 在直线 $AB$ 上，$\gt0$ 表示 $P$ 在 $AB$ 左侧。  
于是乎，枚举每盏灯，挨个判断每条边是否被照到，记录这盏灯对应的区间。
:::success[计算区间]
```cpp
struct Point{
    int x, y, id;
    Point operator-(const Point rhs) const;
};
struct Interval{
    int st, len, id;
    int lft, rgt;
    Interval()=default;
    Interval(int s, int l, int i);
    inline void Mapping(int offset);
    bool operator<(const Interval rhs) const;
};
Point Point::operator-(const Point rhs) const{
    return {(this->x)-rhs.x, (this->y)-rhs.y};
}
inline int Cross(Point a, Point b){
    return a.x*b.y - a.y*b.x;
}
inline bool isOutside(Point x, Point y, Point z){
    return Cross(y-x, z-x) < 0;
    //判断
}

std::vector<Point>poly,lamp;
std::vector<Interval>itvl,i_cpy;
void Solve(){
    rep(id, 1, m){
        //each lamp
        vis.reset();
        int stt = 0;
        rep(i, 1, n){
            Point A = poly[i], B = poly[i%n+1];
            //边 A -> B
            if(isOutside(A, B, lamp[id])) vis[i] = 1;
        }
        int lenn = vis.count();//区间长度=照到的边数
        rep(i, 1, n){
            int pre = (i==1 ? n : i-1);//计算前一条边的序号
            if(vis[i] && !vis[pre]){//这是区间的开始
                stt = i;
                break;
            }
        }
        if(lenn == n) stt = 1;
        itvl.push_back({stt, lenn, id});
    }
}
```
:::
### 贪心
接下来该考虑贪心的事情了。  
我们枚举每个点，作为“断环为链”的起点，并且把得到的所有区间全部“映射”到这条 $1$ 到 $2n$ 的长链上（记住，断环为链要开两倍的链长！）。  
所以，储存“默认区间”最好用区间在环上的起点 $st$，和区间的长度 $len$ 表示。记录值 $offset$ 是“把第 $offset$ 个点当成起点”时，用于计算的偏移量，那么，映射到链上之后，每个区间的左右端点就是这样的：
- $lft=st-offset+1$
- $rgt=(st+len-1)-offset+1$

把这个平移到 $[1,2n]$ 上就行（不够的就 $+n$，超出的就 $-n$）。  
然后就是贪心了，把区间按左端点从小到大排序，记录“枚举到当前区间”时，总共覆盖了第 $1$ **到**第 $cover$ 条边。  
那么，当现在的 $lft \gt cover+1$ 时，就一定盖不住第 $cover+1$ 条边。出现了不连续的情况，返回一个“无答案”的结果。  
否则，对所有的 $lft \le cover+1$ 的区间，贪心的取出“右端点最大”的那个区间，这样能尽可能的减小需要选取的区间数量。  
最后，如果覆盖完了所有 $n$ 条边（即 $cover \ge n$，此时 $cover \gt n$ 的部分，相当于“重复覆盖”），就返回这种答案。最终答案取所有方案中，数量最小的。  
这里枚举断点有个技巧：取每个区间的起点作为断点，这样保证第 $1$ 个边绝对能被盖住。
:::success[贪心部分]
```cpp
inline void Interval::Mapping(int offset){
    lft = st - offset + 1, rgt = st+len-1 - offset + 1;
    while(lft <= 0) lft += n, rgt += n;
}//映射：将环上的区间转移到链上，offset 是起点
bool Interval::operator<(const Interval rhs) const{
    return lft == rhs.lft ? rgt < rhs.rgt : lft < rhs.lft;
}//区间的排序
inline void ResetInter(int offset){
    rep(i, 1, m) itvl[i].Mapping(offset);
}//对每一个区间重新映射
inline std::vector<int> Greed(){
    std::vector<int>res;
    std::sort(itvl.begin()+1, itvl.end());
    int cover = 0;
    rep(i, 1, m){
        if(cover >= n) break;
        if(itvl[i].lft > cover+1) return {};
        int pos = i, maxid = i;
        while(pos <= m && itvl[pos].lft <= cover+1)
            if(itvl[maxid].rgt < itvl[pos++].rgt) maxid = pos-1;
        pos--;
        res.push_back(itvl[maxid].id), cover = itvl[maxid].rgt;
        i = pos;//跳过不需再判断的区间
    }
    if(cover < n) return {};//这里没写导致吃了一发罚时呜呜呜……
    return res;
}
void Solve(){
    //break the ring into a chain
    i_cpy=itvl;//复制一份，因为Greed会改变itvl的顺序
    rep(i, 1, m){
        int offset = i_cpy[i].st;
        ResetInter(offset);
        std::vector<int> tmp = Greed();
        if(tmp.empty()) continue;//没有答案则跳过
        if(ans.empty() || tmp.size() < ans.size()) ans=std::move(tmp);//保存最小数量的方案
    }
}
```
:::
## 代码
预处理区间 $O(Tmn)$，贪心 $m$ 次总共 $O(Tm^{2}+Tm\log m)$（因为有排序），加起来 $O(Tm^{2}+Tmn+Tm^{2}\log m)$，时限是 $10\operatorname{sec}$，真就是 $10^{9}$ 暴力碾过去的……  
会了这俩部分，这题基本上就做出来了。不过，再次强调，注意细节！
:::success[AC Code]
```cpp
//Someone tell Vedal there is a problem with my AI.
#include<iostream>
#include<cstdio>
#include<vector>
#include<bitset>
#include<algorithm>
#define int long long
#define rep(v, s, e) for(int v=(s);v<=(e);v++)
#define dec(v, e, s) for(int v=(e);v>=(s);v--)
const int MAXN = 1e3, MAXM = 1e3;
struct Point{
    int x, y, id;
    Point operator-(const Point rhs) const;
};
struct Interval{
    int st, len, id;
    int lft, rgt;
    Interval()=default;
    Interval(int s, int l, int i);
    inline void Mapping(int offset);
    bool operator<(const Interval rhs) const;
};
int n, m;
std::vector<Point>poly,lamp;
std::vector<Interval>itvl,i_cpy;
std::vector<int>ans;
std::bitset<MAXN<<1|5>vis;
inline int Cross(Point a, Point b);
inline bool isOutside(Point x, Point y, Point z); //z is on x->y 's right
inline void ResetInter(int offset);
inline std::vector<int> Greed();
void Init(), PreSolve(), Input(), Solve(), Answer(), AC();
signed main(){
    AC();
    return 0;
}
void Init(){
    std::ios::sync_with_stdio(false),
    std::cin.tie(0),std::cout.tie(0);
    #ifndef ONLINE_JUDGE
    std::freopen("FILE.in" , "r", stdin );
    std::freopen("FILE.out", "w", stdout);
    #endif
}
void AC(){
    Init();
    int T = 1;
    std::cin >> T;
    while(T--){
        PreSolve();
        Input();
        Solve();
        Answer();
    }
}
void PreSolve(){
    poly.clear();
    lamp.clear();
    itvl.clear();
    poly.push_back({0, 0, 0});
    lamp.push_back({0, 0, 0});
    itvl.push_back({0, 0, 0});
    //喜欢用从 1 开始的下标
    ans.clear();
}
void Input(){
    std::cin >> n >> m;
    int x, y;
    rep(i, 1, n){
        std::cin >> x >> y;
        poly.push_back({x, y, i});
    }
    rep(i, 1, m){
        std::cin >> x >> y;
        lamp.push_back({x, y, i});
    }
}
void Solve(){
    //generating each intervals
    rep(id, 1, m){
        //each lamp
        vis.reset();
        int stt = 0;
        rep(i, 1, n){
            Point A = poly[i], B = poly[i%n+1];
            if(isOutside(A, B, lamp[id])) vis[i] = 1;
        }
        int lenn = vis.count();
        rep(i, 1, n){
            int pre = (i==1 ? n : i-1);
            if(vis[i] && !vis[pre]){
                stt = i;
                break;
            }
        }
        if(lenn == n) stt = 1;
        itvl.push_back({stt, lenn, id});
    }
    //break the ring into a chain
    i_cpy=itvl;
    rep(i, 1, m){
        int offset = i_cpy[i].st;
        ResetInter(offset);
        std::vector<int> tmp = Greed();
        if(tmp.empty()) continue;
        if(ans.empty() || tmp.size() < ans.size()) ans=std::move(tmp);
    }
}
void Answer(){
    if(ans.empty()) return (void)(std::cout << -1 << "\n");
    std::cout << ans.size() << "\n";
    for(int &id : ans) std::cout << id << " ";
    std::cout << "\n";
}
Point Point::operator-(const Point rhs) const{
    return {(this->x)-rhs.x, (this->y)-rhs.y};
}
Interval::Interval(int s,int l, int i):
    st{s}, len{l}, id{i} {}
inline void Interval::Mapping(int offset){
    lft = st - offset + 1, rgt = st+len-1 - offset + 1;
    while(lft <= 0) lft += n, rgt += n;
}
bool Interval::operator<(const Interval rhs) const{
    return lft == rhs.lft ? rgt < rhs.rgt : lft < rhs.lft;
}
inline int Cross(Point a, Point b){
    return a.x*b.y - a.y*b.x;
}
inline bool isOutside(Point x, Point y, Point z){
    return Cross(y-x, z-x) < 0;
}
inline void ResetInter(int offset){
    rep(i, 1, m) itvl[i].Mapping(offset);
}
inline std::vector<int> Greed(){
    std::vector<int>res;
    std::sort(itvl.begin()+1, itvl.end());
    int cover = 0;
    rep(i, 1, m){
        if(cover >= n) break;
        if(itvl[i].lft > cover+1) return {};
        int pos = i, maxid = i;
        while(pos <= m && itvl[pos].lft <= cover+1)
            if(itvl[maxid].rgt < itvl[pos++].rgt) maxid = pos-1;
        pos--;
        res.push_back(itvl[maxid].id), cover = itvl[maxid].rgt;
        i = pos;
    }
    if(cover < n) return {};
    return res;
}
```
:::
## 注意事项
- 一定要判断“是否覆盖完”再返回，不然你就会成功错掉。
- 记得枚举用一份区间的副本，不然顺序改来改去就会出现神秘错误调不出来。
