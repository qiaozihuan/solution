分块做法。很慢。

模拟赛 $B=1$ 在 0.2s 内通过了大样例。搬题人你碰到糯米会不会有灼烧感。

---

考虑单组询问。从左往右扫一遍，需要乘就乘。

设第 $i$ 个数乘了 $b_i$ 次 2，则第 $i+1$ 个数大概至少需要乘 $b_i + \log_2{\frac{a_i}{a_{i+1}}}$ 次 2。那么递推方程大概是 $b_{i + 1} = \max(b_i + v_i, 0)$，求 $\sum b_i$。注意 $v_i$ 可能为负。

操作大概只有结合律，考虑按块长为 $B$ 分块，对于每一块预处理某个 $x$ 执行整块的操作后会变成多少，以及对 $\sum$ 的贡献。注意到只要 $x$ 不小于 $v_i$ 的任意区间求和，就不需要取 $\max$ 操作，从而可以 $O(1)$ 计算。而较小的 $x$ 直接预处理。

最劣情况**似乎**是所有 $v_i = -\log V$，因此 $x$ 需要预处理到 $O(B\log V)$。这么做是 $O(nB \log V + qB + nq/B)$ 的，过不去。

考虑优化。其实我们可以分析出：$v_i$ 的区间和 $\ge -\log V$，也就是说，我们的预处理只用处理到 $O(\log V)$ 级别！

证明是容易的，考虑对 $[i,j]$ 的求和，注意 $v_i$ 是向上取整，从而 $\sum v_i \ge \sum \log_2{\frac{a_i}{a_{i+1}}} = \log_2 \frac{a_i}{a_{j+1}} \ge -\log V$。

取 $B = O(\sqrt{n})$，则复杂度优化为 $O(n \log V + q \sqrt{n})$，可以通过。

----

考场代码如下，懒得修了，这个做法很好写。

~~我怎么一天换一个码风。~~

```cpp
#include<bits/stdc++.h>
#define vi vector<int>
#define pii pair<int,int>
#define vp vector<pii>
#define mp make_pair
#define ms multiset
#define x first
#define y second
#define pb push_back
#define pp pop_back
#define is insert
#define es erase
#define cl clear
#define db double
#define rep(i,a,b) for(int i=a;i<=b;i++)
#define per(i,a,b) for(int i=a;i>=b;i--)
#define cmn(x,y) x=min(x,y)
#define umn(x,y,a,b) if(x>y)x=y,a=b
#define cmx(x,y) x=max(x,y)
#define umx(x,y,a,b) if(x<y)x=y,a=b
#define ad(x,y) (x+=y)%=mod
#define lb lower_bound
#define gc getchar
#define pc putchar
#define i1 __int128
#define ls p<<1
#define rs p<<1|1
#define md (t[p].l+t[p].r>>1)
#define all(x) x.begin(),x.end()
using namespace std;
typedef long long ll;
const int maxn=2.5e5+5,maxm=1e7+5,B=500;
const ll inf=1e18;
ll rd(){ll x=0;char c=gc();while(c<48)c=gc();while(c>47)x=x*10+c-48,c=gc();return x;}
void wr(ll x){if(x<0)return pc('-'),wr(-x);if(x>=10)wr(x/10);pc(x%10+'0');}void wr(ll x,char c){wr(x),pc(c);}
int n,m,q;ll a[maxn],v[maxn],ql[maxm],bl[maxn],br[maxn],be[maxn],to[maxn/B+10][65],su[maxn/B+10][65];
ll qlg(ll x){ll res=0;while(x>=1e7)res++,x>>=1;return res+ql[x];}
ll getv(ll x,ll y){if(x==y)return 0;if(x<y)return -qlg(y/x);return qlg((x-1)/y)+1;}
void Main(){n=rd(),q=rd(),ql[0]=-1;rep(i,1,1e7)ql[i]=ql[i>>1]+1;rep(i,1,n)a[i]=rd();rep(i,1,n-1)v[i]=getv(a[i],a[i+1]);
    m=(n-1)/B+1;rep(i,1,m)bl[i]=(i-1)*B+1,br[i]=min(i*B,n);rep(b,1,m)rep(i,bl[b],br[b])be[i]=b;
    rep(b,1,m)rep(x,0,60){to[b][x]=x,su[b][x]=0;rep(i,bl[b],br[b]){su[b][x]+=(to[b][x]=max(to[b][x]+v[i],0ll));}}
    rep(b,1,m){int x=61;to[b][x]=0;rep(i,bl[b],br[b]){su[b][x]+=(to[b][x]+=v[i]);}}
    while(q--){int l=rd(),r=rd()-1;if(l>r){puts("0");continue;}if(be[r]-be[l]<=1){ll x=0,s=0;rep(i,l,r)s+=(x=max(x+v[i],0ll));wr(s,10);continue;}
        ll x=0,s=0,pl=be[l],pr=be[r];rep(i,l,br[pl])s+=(x=max(x+v[i],0ll));
        rep(b,pl+1,pr-1){if(x<=60)s+=su[b][x],x=to[b][x];else s+=su[b][61]+(br[b]-bl[b]+1)*x,x+=to[b][61];}
        rep(i,bl[pr],r)s+=(x=max(x+v[i],0ll));wr(s,10);
    }
}int main(){int t=1;while(t--)Main();}
```
