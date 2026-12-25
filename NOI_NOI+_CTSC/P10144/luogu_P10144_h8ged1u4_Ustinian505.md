~~线上选手~~

简要题意就不写了，直接开始分析！

## 如何检查 $h_{1\sim n}$ 是否合法

一点显然的分析，$L\leftarrow 2L$，此时 $L$ 的小数部分为 $0/0.5$（这样就可满足所有 $a,L-b$ 之间的大小比较）。那么我们将 $h_i\leftarrow 2h_i$，此时 $L$ 为非负整数。

设 $g_i=[r_i=L-h_i]$。假如 $L$ 确定，设 $f_{i,0/1}$ 表示考虑 $1\sim i$ 且 $g_i=0/1$ 是否可行，转移判断是否满足 $r_{i-1}<r_i$ 即可。

是否存在合法的 $L$ 是问题的关键。分析上文的转移，存在三种情况：

设 $s=h_{i-1}+h_i$。

1. $h_{i-1}<h_i$：
	
    - $g_{i-1}=0$：
    	
        - $g_i=0$，对 $L$ 没有限制。
        - $g_i=1$，$L>s$。
    - $g_{i-1}=1$：
   			
        - $g_i=0$，$L<s$。
        - $g_i=1$，不存在合法 $L$。
        
2. $h_{i-1}>h_i$：

	  - $g_{i-1}=0$：
    	
        - $g_i=0$，不存在合法 $L$。
        - $g_i=1$，$L>s$。
    - $g_{i-1}=1$：
   			
        - $g_i=0$，$L<s$。
        - $g_i=1$，对 $L$ 没有限制。

3. $h_{i-1}=h_i$：
	
    - $g_{i-1}=0$：
    	
        - $g_i=0$，不存在合法 $L$。
        - $g_i=1$，$L>s$。
    - $g_{i-1}=1$：
   			
        - $g_i=0$，$L<s$。
        - $g_i=1$，不存在合法 $L$。

三种情况类似，且对 $L$ 的限制为值域的前后缀，这启示我们维护合法 $L$ 的取值区间。

设 $f_{i,0/1}$ 表示满足 $1\sim i$ 的限制且 $g_i=0/1$ 时 $L$ 的取值范围，则转移为：

1. $h_{i-1}<h_i$：$f_{i,0}=f_{i-1,0}\cup(f_{i-1,1}\cap (-\infty,s)),f_{i,1}=f_{i-1,0}\cap (s,+\infty)$。
2. $h_{i-1}>h_i$：$f_{i,0}=f_{i-1,1}\cap (-\infty,s),f_{i,1}=f_{i-1,1}\cup (f_{i-1,0}\cap (s,+\infty))$。
3. $h_{i-1}=h_i$：$f_{i,0}=f_{i-1,1}\cap (-\infty,s),f_{i,1}=f_{i-1,0}\cap (s,+\infty)$。

什么时间复杂度？

$f_{i,0/1}$ 维护的是合法区间集合，单次交并复杂度 $O(|f_i|)$，总时间复杂度 $O(n^2)$？ 

手摸可以发现转移的特殊性导致 **$f_{i,0/1}$ 都有 $\leq 1$ 个区间，且 $f_{i,0/1}$ 有包含关系**。这是关键结论，但其实比较显然，可以归纳证明。

于是对于 $f_{i,0/1}$ 只用维护 $[l,r]$ 表示合法的 $L$ 即可，转移 $O(1)$，总时间线性，最终答案为 $[f_{n,0}\cup f_{n,1}\neq \emptyset]$。

枚举 $u$，然后计算所有 $f_{v>u,0/1}$ 来统计答案，总时间 $O(n^2)$，期望得分 $44$ 分。

## 分治优化

统计序列上的区间信息，常常使用分治算法。递归到 $[l,r]$ 时处理所有 $u\in [l,mid],v\in (mid,r]$ 的区间。只要处理长度为 $n$ 的区间能做到优于 $O(n^2)$，就能实现全局优于 $O(n^2)$。

回到这道题，考虑怎么处理跨过中点的区间呢。平方的解法相当于维护出满足 $[u,v]$ 的 $L$ 的区间是否为空集，在这里只需要知道满足 $[u,mid],[mid,v]$ 的 $L$ 的区间是否有交集即可。

设 $A_{i\leq mid,0/1},B_{i>mid,0/1}$ 分别表示左半边和右半边到中间的合法 $L$ 区间，$A$ 的转移类似 $B$，只是把 $h_{i-1},h_i$ 反过来罢了。可以线性求出。

设 $a_{i\leq mid}=A_{i,0}\cup A_{i,1},b_{i>mid}=B_{i,0}\cup B_{i,1}$，则 $[l,r]$ 对答案的贡献为 $\sum_{u=l}^{mid}{\sum_{v=mid+1}^r{[a_u\cap b_v\neq \emptyset]}}$。

这里有一个问题，需要满足 $a_u,b_v$ 是 $mid,0/1$ 中同一个转移得到的，不然会多算。处理 $mid,0/1$ 的初值然后算两遍即可。

暴力计算是平方的，但是 $a_{i+1}\subset a_i,b_{i-1}\subset b_i$（点越多限制越大嘛），所以对于 $u$ 来说合法的 $v$ 是一段前缀，$u$ 减小时合法前缀不增，双指针维护即可。算两遍后取更大的那一个前缀。时间复杂度线性。 

总时间复杂度 $O(n\log n)$，非常好写。

代码~

```cpp
#define L(i,s,t) for(int i=(s);i<=(t);++i)
#define R(i,s,t) for(int i=(s);i>=(t);--i)
#define T(i,s,t) for(int i=(s);i< (t);++i)
#define iV inline void
#define iI inline int
#define ll long long
#define iB inline bool
#define il inline ll
using namespace std;
const int N=5e5+3;
const ll inf=1e13;
il min(ll x,ll y) {return x<y?x:y;}
il max(ll x,ll y) {return x>y?x:y;}
int n,a[N];
ll h[N],ans;
struct it{ll l,r;iB emp() {return l>r;}}f[N][2],g[N];
it operator+(it A,it B) {return {min(A.l,B.l),max(A.r,B.r)};}
it operator*(it A,it B) {return {max(A.l,B.l),min(A.r,B.r)};}
iV solve(int l=1,int r=n) {
    if(l==r) return;
    int mid=(l+r)>>1;
    solve(l,mid),solve(mid+1,r);
    L(i,l,mid) a[i]=mid;
    auto sol=[&](int _){
        f[mid][_]={0,inf},f[mid][_^1]={inf,0};
        R(i,mid-1,l) {
            ll s=h[i]+h[i+1];it a={s+1,inf},b={0,s-1};
            if(h[i]<h[i+1]) f[i][0]=f[i+1][0]+f[i+1][1]*a,f[i][1]=f[i+1][0]*b;
            if(h[i]>h[i+1]) f[i][1]=f[i+1][1]+f[i+1][0]*b,f[i][0]=f[i+1][1]*a;
            if(h[i+1]==h[i])f[i][0]=f[i+1][1]*a,f[i][1]=f[i+1][0]*b;
        }
        L(i,mid+1,r) {
            ll s=h[i]+h[i-1];it a={s+1,inf},b={0,s-1};
            if(h[i-1]<h[i]) f[i][0]=f[i-1][0]+f[i-1][1]*b,f[i][1]=f[i-1][0]*a;
            if(h[i-1]>h[i]) f[i][1]=f[i-1][1]+f[i-1][0]*a,f[i][0]=f[i-1][1]*b;
            if(h[i-1]==h[i])f[i][0]=f[i-1][1]*b,f[i][1]=f[i-1][0]*a;
        }
        L(i,l,r) g[i]=f[i][0]+f[i][1];
        for(int i=mid,j=r;i>=l;--i) {
            while(j>mid&&(g[i]*g[j]).emp()) --j;
            a[i]=max(a[i],j);
        }
    };
    sol(0),sol(1);
    L(i,l,mid) ans+=a[i]-mid;
}
int main() {
    ios::sync_with_stdio(0),cin.tie(0);
    cin>>n;
    L(i,1,n) cin>>h[i],h[i]<<=1;
    solve();
    cout<<ans;
    return 0;
}
```
