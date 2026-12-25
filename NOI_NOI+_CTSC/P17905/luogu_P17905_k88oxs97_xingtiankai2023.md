本文假设读者已经做完了 [P17904 白沙的水族馆（normal version）](https://www.luogu.com.cn/problem/P17904)，如果还没有做过的可以参考 [题解](https://www.luogu.com.cn/problem/solution/P17905)。  
# 思路
对于风力 $x$，设 $p$ 为 $x$ 的最小素因子，对于第 $k$ 面墙，若 $k<p$，则 $k$ 一定不会被吹倒，我们称 $(k,x)$ 为 $x$ 的一个平凡合法对，而对于一个 $k\ge p$，若其在风力 $x$ 不会被吹倒，则称 $(k,x)$ 为一个非平凡合法对。  
注意到在题目条件下总的非平凡合法对的数目只有约 $6.1\times 10^5$ 个。  
于是我们可以预处理出所有的非平凡合法对，并将其存在对应的墙下。  
然后按 $n$ 从小到大枚举每一个询问，开两个树状数组，$fw_0$ 维护最小质因子 $>n$ 的位置，$fw_1$ 维护额外的贡献（包括非平凡合法对以及质因子 $\le n$ 的位置的平凡合法对个数），答案即为 $n\times fw_0(l,r)+fw_1(l,r)$。  
时间复杂度：$O(n\log n)$。
# 代码
```
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#ifdef _WIN32
    #define getchar _getchar_nolock
#else
    #define getchar getchar_unlocked
#endif
inline int read() {
    int x=0,f=1;char chr=getchar();
    while (chr<'0'||'9'<chr){if(chr=='-')f=-f;chr=getchar();}
    while ('0'<=chr&&chr<='9'){x=x*10+chr-'0';chr=getchar();}
    return x*f;
}
const int N = 1e5 + 10;
const int M = 1e4 + 10; // <=N的质数的个数
int T;
struct Node {
    int n,l,r;
    int id;
    #define n(i) node[i].n
    #define l(i) node[i].l
    #define r(i) node[i].r
    #define id(i) node[i].id
} node[N];
int ans[N];
int v[N],v2[N]; // 最小质因数，次小质因数（若没有则为0）
int prime[M],cnt;
void init(int n) {
    for (int i = 2; i <= n; i++) {
        if (v[i] == 0) {
            v[i] = prime[++cnt] = i;
        }
        for (int j = 1; j <= cnt && prime[j] <= v[i] && prime[j] <= n / i; j++) {
            v[i * prime[j]] = prime[j];
            if (i % prime[j] == 0) {
                v2[i * prime[j]] = v2[i];
            }
            else {
                v2[i * prime[j]] = v[i];
            }
        }
    }
}
vector<int> vec[N]; // 第i面玻璃会被哪几天吹倒
vector<int> day[N]; // 最小质因数为p的有哪几天
void calc(int x,int n) {
    if (v2[x]) {
        n = min(n,v2[x]);
    }
    int p = v[x];
    for (ll i = p;; i *= p) {
        if (i * p <= n) {
            for (ll j = 2; j <= p; j++) {
                vec[j * i - 1].push_back(x);
                // cout << "j * i - 1 = " << j * i - 1 << " x = " << x << "\n";
            }
        }
        else {
            for (ll j = 2; j * i <= n; j++) {
                vec[j * i - 1].push_back(x);
                // cout << "j * i - 1 = " << j * i - 1 << " x = " << x << "\n";
            }
            break;
        }
    }
}
int mxn; // n的最大值
int mxr; // r的最大值
ll fw[2][N]; // 树状数组
void add(ll fw[],int x,int v) {
    for (; x <= mxr; x += x & -x) {
        fw[x] += v;
    }
}
ll sum(ll fw[],int x) {
    ll ans = 0;
    for (; x; x -= x & -x) {
        ans += fw[x];
    }
    return ans;
}
int main() {
    T = read();
    for (int i = 1; i <= T; i++) {
        n(i) = read(),l(i) = read(),r(i) = read();
        id(i) = i;
        mxn = max(mxn,n(i));
        mxr = max(mxr,r(i));
    }
    init(mxr);
    sort(node + 1,node + T + 1,[](Node a,Node b) {return a.n < b.n;});
    for (int i = 2; i <= mxr; i++) {
        calc(i,mxn + 1);
        day[v[i]].push_back(i);
        fw[0][i]++;
        int j = i + (i & -i);
        if (j <= mxr) {
            fw[0][j] += fw[0][i];
        }
    }
    for (int i = 1,j = 0; i <= T; i++) {
        if (l(i) == 1) {
            ans[id(i)] += n(i);
            l(i)++;
        }
        while (j < n(i)) {
            j++;
            for (int k : vec[j]) {
                add(fw[1],k,1);
            }
            for (int k : day[j]) {
                add(fw[0],k,-1);
                add(fw[1],k,j - 1);
            }
        }
        ans[id(i)] += n(i) * (sum(fw[0],r(i)) - sum(fw[0],l(i) - 1)) + sum(fw[1],r(i)) - sum(fw[1],l(i) - 1);
    }
    for (int i = 1; i <= T; i++) {
        cout << ans[i] << "\n";
    }
    return 0;
}
```
