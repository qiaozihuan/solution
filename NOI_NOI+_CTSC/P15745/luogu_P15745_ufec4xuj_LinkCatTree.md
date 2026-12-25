场切了，感觉没有紫。

抽象一下题意，给定一个长度为 $n$、值域为 $[1,n]$ 的整数序列 $F$，求有多少个长度为 $n$、值域为 $[1.n]$ 的整数序列 $G$ 满足 $F_{G_i}=G_{F_i}$。对于类似的复合序列问题，一个常见 Trick 是对于某个序列建出所有 $a_i \rightarrow i$ 的有向边。不难发现我们得到图其实是一个**外向基环树森林**。

考虑在本题中如上转化的形式，我们对 $F$ 建图，发现一条边 $u \rightarrow v$ 对应限制：$G_u=F_{G_v}$。我们不妨将每棵基拉树环出来考虑，对于环我们发现只要确定了**某一个点**上的 $G$ 值即可确定**整个环**的 $G$ 值。考虑到数据范围支持 $\mathcal{O}(n^2)$ 的做法，我们直接暴力地枚举确定环上的值判断即可。

对于一组可行的环上的值，我们需要考虑**子树**中的点有哪些取值，可以设计动态规划：令 $f_{u,i}$ 表示在 $u$ 子树中，$G_u=i$ 的方案数。转移也是比较简单的：$\displaystyle f_{u,i}=\prod_{v \in son_u}\sum_{F_j=i}f_{v,j}$，不难发现求和符号总共枚举的 $j$ 数量严格为 $n$，均摊转移为 $\mathcal{O}(1)$，可以在 $\mathcal{O}(n^2)$ 复杂度处理出 $f$。

综上，我们在 $\mathcal{O}(n^2)$ 复杂度内解决了本题。

```cpp
%:include <bits/stdc++.h>
using namespace std;

#define il inline
template <typename T>
il void read(T& x) {
	static_assert(is_integral<T>::value);
	x=0; int ch=getchar(),negat=0;
	for(;!isdigit(ch);ch=getchar()) negat^=(ch=='-');
	for(;isdigit(ch);ch=getchar()) x=(x<<3)+(x<<1)+(ch&15);
	negat&&(x=1+~x);
}
template <typename T,typename ...args>
il void read(T& x,args& ...res) {read(x),read(res...);}
char buf[31];
template <typename T>
il void write(const T& x) {
	static_assert(is_integral<T>::value);
	T tmp=x<0?(putchar('-'),1+~x):x; int tp=0;
	do {buf[++tp]=(tmp%10)|48;} while(tmp/=10);
	while(tp) putchar(buf[tp--]);
}

#define MADD(x,y)\
	(((x)+=(y))>=Mod)&&((x)-=Mod)
#define eb emplace_back
#define Endl putchar('\n')
const int N=5005;
const int Mod=998244353;
int n,a[N],b[N],ans;
int tp,stk[N],vis[N];
int cnt,cir[N],tag[N],f[N][N];
vector<int> edg[N],gde[N];

int main() {
    read(n),ans=1;
    for(int i=1;i<=n;i++) {
        read(a[i]),edg[a[i]].eb(i),gde[i].eb(a[i]);
    }
    static function<void(int)> dfs=[&](int u)->void {
        if(vis[u]) {
            while(stk[tp]!=u) {
                cir[++cnt]=stk[tp--];
                tag[cir[cnt]]=1;
            }
            cir[++cnt]=u,tag[u]=1;
        }
        else {
            vis[stk[++tp]=u]=1;
            for(const int& v:gde[u]) dfs(v);
            --tp; // pop u !!!
        }
    };
    static function<void(int)> solve=[&](int u)->void {
        vis[u]=1;
        for(int i=1;i<=n;i++) f[u][i]=1;
        for(const int& v:edg[u]) if(!tag[v]) {
            solve(v);
            for(int i=1;i<=n;i++) {
                int res=0; // forall a[j] = i
                for(const int& j:edg[i]) MADD(res,f[v][j]);
                f[u][i]=1LL*f[u][i]*res%Mod;
            }
        }
    };
    for(int i=1;i<=n;i++) if(!vis[i]&&edg[i].size()) {
        cnt=tp=0,dfs(i); int tmp=0;
        for(int j=1;j<=cnt;j++) solve(cir[j]);
        for(b[cnt]=1;b[cnt]<=n;b[cnt]++) {
            for(int k=cnt;k>1;k--) b[k-1]=a[b[k]];
            if(a[b[1]]!=b[cnt]) continue ; int res=1;
            for(int k=1;k<=cnt;k++) res=1LL*res*f[cir[k]][b[k]]%Mod;
            MADD(tmp,res);
        }
        ans=1LL*ans*tmp%Mod;
    }
    write(ans),Endl;
	return 0;
}
```
