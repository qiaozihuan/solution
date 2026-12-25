[P17167 [CEOI 2026] Towers](https://www.luogu.com.cn/problem/P17167)

括号匹配，反悔贪心。

我们先考虑若选择了连接 $(a,b),(a<b)$ 两个计算机，最终得分是怎么组成的，发现是 $a$ 往左走一段，再走到 $a$，再经过 $(a,b)$ 区间到达 $b$，再从 $b$ 向右走一段，再走回到 $b$。

可以把价值拆成三段，$a$ 左边的，$(a,b)$ 之间的，$b$ 右边的，最后这三段求总和。考虑到钦定一个 $a$ 是左端点时，不考虑右端点 $b$ 的具体位置，$a$ 左边段的最大价值也不改变；右端点同理。这样我们就可以预处理出每一个点作为左、右端点时，其左、右段的价值。同样的，$(a,b)$ 中间的段本质是一个前缀和。

设 $fl_i,fr_i$ 表示 $i$ 点左右两侧段的价值，$sum_i$ 表示前缀和，则连接 $(a,b)$ 造成的贡献为 $fl_a+fr_b+sum_b-sum_a$，可以发现这个式子与具体的 $(a,b)$ 匹配方案无关，而只跟每个点作为左右端点有关，我们只需要保证最后可以让每个点找到对应连接的点即可，这是一步很强的转化。

由此可以将题目转换成括号匹配问题，每一个点选择作为左括号/右括号，分别代表作为左右端点，最后合法就要求这个括号序列得是合法的。将点排序后，$dp_{i,j}$ 表示位置为 $i$，还剩 $j$ 个未匹配的左括号，这样可以做到 $n^2$ 的 dp。不够优秀，考虑进一步优化。

发现这样的括号匹配 dp 问题是反悔贪心的经典应用，考虑反悔贪心。遍历序列，若 $i\bmod 2=0$ 则直接插入右括号，默认此时的序列一定是合法的括号序列；若 $i\bmod 2=1$ 则考虑有可能是 $i$ 放左括号，或者是 $i$ 放右括号，将前面的一个转换价值最大的右括号转换成左括号，这样在所有的奇数位置都有一个未匹配的左括号。

具体的实现可以将奇数位置也作为右括号加入，然后在堆中取一个 $val_{left}-val_{right}$ 最大的点将该点转换成左括号，这样就可以 $O(n\log n)$ 通过这道题目。

::::info[code]

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
#define i128 __int128
#define ull unsigned long long
#define rep(i,X,Y) for ( int i=(X);i<=(int)(Y);++i)
#define per(i,X,Y) for ( int i=(X);i>=(int)(Y);--i)
#define pii pair<int,int>
#define pll pair<long long,long long>
#define fi first
#define se second
#define ALL(X) X.begin(),X.end()
#define SZ(X) (int)X.size()
#define pb push_back
#define eb emplace_back
const bool MUL=true;
const int N=2e5+10,M=2e5+10;

int n,m,a[N],b[M];
ll f,fl[N],fr[N],sum[M+N],lmx[M+N],rmx[M+N];
vector<int> V;
#define pos(x) (lower_bound(ALL(V),x)-V.begin())
void print(i128 x) {
    if(x<0) {
        cout<<'-';
        x=-x;
    }
    if(x==0) return;
    print(x/10);
    cout<<(int)(x%10);
}
int Solve() {
    cin>>n>>m>>f;
    V.clear();
    rep(i,1,n) cin>>a[i],V.push_back(a[i]);
    rep(i,1,m) cin>>b[i],V.push_back(b[i]);
    sort(a+1,a+n+1); sort(b+1,b+m+1);
    V.push_back(-1);
    sort(ALL(V)); V.erase(unique(ALL(V)),V.end());

    rep(i,0,V.size()-1) sum[i]=0;
    rep(i,1,m) {
        int p=pos(b[i]);
        sum[p]+=f;
    }
    rep(i,1,V.size()-1) sum[i]+=sum[i-1];
    lmx[0]=-1e18; rep(i,1,V.size()-1) lmx[i]=max(lmx[i-1],-sum[i-1]+2*V[i]);
    rmx[V.size()]=-1e18; per(i,V.size()-1,1) rmx[i]=max(rmx[i+1],sum[i]-2*V[i]);

    rep(i,1,n) {
        int p=pos(a[i]);
        fl[i]=fr[i]=0;
        fl[i]=sum[p]-2*a[i]+lmx[p];
        fr[i]=-sum[p]+2*a[i]+rmx[p];
    }

    i128 ans=0; 
    priority_queue<ll> q;
    rep(i,1,n) {
        ll f1=fl[i]+a[i]-sum[pos(a[i])];
        ll f2=fr[i]-a[i]+sum[pos(a[i])];
        ans+=f2;
        q.push(f1-f2);
        if(i&1) {
            ans+=q.top(); q.pop();
        }
    }
    print(ans);
    cout<<'\n';
    return 0;
}
signed main() {
    ios::sync_with_stdio(false); cin.tie(nullptr); cout.tie(nullptr);
    // freopen("test.in", "r", stdin); freopen("test.out", "w", stdout);
    int T=1; if(MUL) cin>>T; while (T--) { Solve(); }
    return 0;
}
```

::::
