[P17388 [PacNW 2025] Server Room](https://www.luogu.com.cn/problem/P17388)

---

此题解中将 $r,c$ 分别称为 $n,m$。

### 题目大意
有 $n\times m$ 的网格，每个格子可能有三种状态：已开启服务器，有但未开启服务器，无服务器。

现在只能进行开启服务器的操作，但是需要保证不可有两个相邻的开启的服务器。问最多能再开启多少服务器。

### 解题思路
首先题目询问的是**新开启**的服务器的最大数量，已经开启的不计入答案。我们应当保证已开启的服务器周围不存在其他开启的服务器，但同时我们又不可能关闭已开启的服务器，因此已开启的服务器四周是**不可能新开启**其他服务器的。于是我们可以将已开启的服务器及其四周都修改为“无服务器”的状态，同时不影响答案统计。那么现在所有格子只有两种状态了：可以被开启和不可以被开启（没有服务器的当然不可以开启）。

由于题目询问的是“最大值”及“方案数”，于是考虑使用动态规划求解。观察到数据范围有：$1\le n\cdot m \le 400$，即 $1 \le \min(n,m) \le 20$。自然想到**状压 DP**。

类似的状压 DP 题目：[P1879](https://www.luogu.com.cn/problem/P1879) [P1896](https://www.luogu.com.cn/problem/P1896) [P2704](https://www.luogu.com.cn/problem/P2704)。

我们首先解决第一个问题：最多能新开启多少服务器？

状态设计就比较套路了。定义 $dp_{i,j}$ 表示考虑到第 $i$ 列，当前列的状态为 $j$ 时（$j$ 的二进制每一位 $0$ 表示这一位未开启，$1$ 表示这一位开启），最多能新开启多少服务器。

至于状态转移，自然是枚举前一列在当前列状态下的合法状态（假设当前列的状态为 $s1$，前一列的状态为 $s2$，则当且仅当 $s1 \land s2 = 0$ 时合法，因为不能有相邻且同时开启的服务器）。同时若记当前列网格原本的二进制状态为 $s3$，那么显然有 $s1 \land s3 = s1$ 时才可能是合法状态。记 $j$ 的二进制中 $1$ 的个数为 $p$，那么状态转移方程就是：

$$dp_{i,s1} = \begin{cases}
  \max \limits_{s1 \land s2 = 0} dp_{i-1,s2} + p & s1 \land s3 = s1\\
  0 & s1 \land s3 \ne s1
\end{cases}$$

然后是问题二，有多少方案？类似地，我们定义 $ans_{i,j}$ 表示在第 $i$ 列 $j$ 的状态下，要达成开启最多的服务器有多少方案。这个的统计较为简单，每次找到最优解的时候统计一下即可。

### 实现优化
状态压缩显然只能压短的那一条边。为了编码方便，我们在 $n>m$ 的时候交换一下 $n$ 和 $m$，同时旋转一下网格。于是就可以保证 $1 \le n \le 20$。

空间方面：如果不进行优化，那么空间复杂度将会是 $O(2^n\cdot m)$ 的。在极限情况下，$2^n \cdot m = 2^{20} \times 20 = 20971520$，那么数组 $ans$ 和 $dp$ 将会占据总共约 $2$ GB 的空间。这显然是不可接受的。观察到每一列的状态转移都只与上一列有关，于是使用滚动数组滚掉第一维，空间可以大大降低。

时间方面：我们设计的动态规划一共有 $2^n \cdot m$ 个状态，同时每个状态的转移都是 $O(2^n)$ 的，总的复杂度为 $O(2^{2n} \cdot m)$ 的，绝对超时。

首先我们尝试减少状态总数。一共有 $m$ 列这个是绝对无法改变的，只能尝试降低单行内的状态数。题目要求每个状态对应的二进制中任意两个 $1$ 都不能相邻，考虑预处理。我们可以先枚举所有状态，检查是否存在相邻的两个 $1$，若存在直接舍弃，后面不再枚举。自己尝试后可以发现，在 $n$ 取最大值 $20$ 的时候，仅有 $17711$ 种合法状态。所以这是一个极大的优化。

但是预处理后的时间复杂度仍然很高，还是需要优化。注意到由于网格的限制，每一列合法的状态其实是比 $17711$ 要少不少的。于是我们可以在每一列进行转移的同时记录下哪些状态在当前列是合法的，以优化下一列的转移。

### 代码实现
```cpp
#include<bits/stdc++.h>
#define int long long
#define pii pair<int,int>
#define st first
#define nd second
using namespace std;
const int N=405;
const int MOD=998244353;
int n,m;
int mp[N][N];
int tmp[N][N];
vector<pii> cand;
int ans[2][1<<20];
int dp[2][1<<20];
vector<int> can[N];

int add(int a,int b) {//加法+取模
    return (a+b>=MOD)?(a+b-MOD):(a+b);
}

void read() {
    cin>>n>>m;
    for(int i=1;i<=n;i++) {
        for(int j=1;j<=m;j++) {
            char c;
            cin>>c;
            mp[i][j]=c-'0';
        }
    }
    if(n>m) {//保证n<=m
        for(int i=1;i<=n;i++) {
            for(int j=1;j<=m;j++) {
                tmp[j][i]=mp[i][j];
            }
        }
        swap(n,m);
        for(int i=1;i<=n;i++) {//旋转使之与新的n,m对应
            for(int j=1;j<=m;j++) {
                mp[i][j]=tmp[i][j];
            }
        }
    }
    return ;
}

void init() {
    for(int i=1;i<=n;i++) {//第1列转移时不需要考虑上一列
        mp[i][0]=1;
    }
    for(int i=1;i<=n;i++) {
        for(int j=1;j<=m;j++) {
            if(mp[i][j]==2) {//如果这个位置有已开机的服务器，直接将其和四周设为“不可开机”状态
                mp[i][j]=mp[i+1][j]=mp[i-1][j]=mp[i][j-1]=mp[i][j+1]=0;
            }
        }
    }
    for(int s=0;s<(1<<n);s++) {
        if(s&(s>>1)) continue;
        int cnt=__builtin_popcountll(s);
        cand.push_back({s,cnt});//预处理所有可能的状态及其中1的个数
    }
    ans[0][0]=1;//初始化
    can[0].push_back(0);//第0列不可能有开机的服务器，故只有0一种状态
    return ;
}

bool check(int s,int l) {//判断当前状态在这一列是否合法
    for(int i=1;i<=n;i++) {
        if((s>>(i-1))&1) if(mp[i][l]==0) {
            return false;
        }
    }
    return true;
}

void solve() {
    read();
    init();
    for(int i=1;i<=m;i++) {
        int l=i&1;
        for(auto state:cand) {
            int s=state.st;
            int num=state.nd;
            int maxn=-1,sum=0;
            if(!check(s,i)) continue;//该状态不合法
            for(int ls:can[i-1]) {//枚举上一列的所有合法状态
                if(s&ls) continue;//有相邻且同时开机的服务器
                if(dp[l^1][ls]>maxn) {
                    maxn=dp[l^1][ls];
                    sum=ans[l^1][ls];//找到了新的最大值
                }
                else if(dp[l^1][ls]==maxn) {
                    sum=add(sum,ans[l^1][ls]);//同一个最大值，累加方案
                }
            }
            dp[l][s]=num+maxn;
            ans[l][s]=sum;
            if(maxn!=-1) can[i].push_back(s);//如果这个状态无法达到，那就没有必要参与下一列的转移了
        }
    }
    int ans1=0,ans2=0;
    for(int state:can[m]) {//统计答案
        if(dp[m&1][state]>ans1) {
            ans1=dp[m&1][state];
            ans2=ans[m&1][state];
        }
        else if(dp[m&1][state]==ans1) {
            ans2=add(ans2,ans[m&1][state]);
        }
    }
    cout<<ans1<<' '<<ans2;
    return ;
}

signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    solve();
    return 0;
}
```
