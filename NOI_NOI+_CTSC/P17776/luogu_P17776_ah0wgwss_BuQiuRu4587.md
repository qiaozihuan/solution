稍微优一点点，但其实很搞笑，仅供参考。

关于这种图的联通性问题，都是非常难以做更优的，所以不妨考虑一点很暴力的东西。并且数据范围中的 $n\times m\le ....$ 似乎在提示我们做 $O(nm\times\min(n,m))$，于是对着根号分治想一想。

虽然此时并没有一个很清晰的根号结构，但是不难想到一个 $O(n^2m)$ 的做法，那就是直接枚举点对 $(i,j)$，求出 $f_{i,j}$ 表示有多少张图中它们联通，直接算答案就好了。

第二部分怎么做呢？

答案式的 $\prod$ 看起来就是加密，所以应该要求出所有的 $ans_u=\sum\limits_{i,j}[\text{LCA}(i,j)=u]g(f(i,j))$。

再次强调图的联通性问题很困难，我们几乎不太可能低于 $O(n^2)$ 计算的出来 $f_{i,j}$ 的值，而此时复杂度不能带 $O(n^2)$，所以只能看看贡献函数 $g(x)=Ax^2+Bx+C$ 的特殊形式。

如果 $g(x)=C$，那就简单了，直接统计有多少点对 $\text{LCA}=u$ 就行。

如果 $g(x)=Bx$，似乎也不难，因为可以对每一张图拆贡献，我们一张图一张图的考虑，把某一张图的一个联通块 $G$ 拿出来，对 $G$ 建出虚树。对于虚树节点 $x$，记 $v_x$ 为子树内 $G$ 中的点，那么可以对节点 $x$ 贡献 $B\times(v_x^2-\sum\limits_{x\to y}v_y^2)$，$y$ 是 $x$ 在虚树上的儿子。

显然可以提前排序节点 dfn 序，所以建虚树的复杂度是线性的，预处理复杂度为 $O(nm\log n)$。

那好像此时这部分复杂度也才只有 $O(nm)$。

但是 $Ax^2$ 不是一个线性函数，不过也没关系，我们可以尝试继续拆贡献，考虑平方的组合意义。

即 $f(i,j)^2$ 到底是什么，容易发现 $f(i,j)^2=\sum\limits_{G_1,G_2} [(i,j) 在 G_1 联通][(i,j) 在 G_2 联通]$。

于是贡献又被拆开了，和处理 $Bx$ 唯一的区别就是，拆贡献时使用了两张图，所以枚举图二元组部分复杂度 $O(m^2)$。找出一个在两张图中都联通的极大点集也是可以线性求出的（使用双关键字排序，类似后缀数组的那个计数排序即可），于是再次上虚树，复杂度为 $O(nm^2)$。

此时已经做到 $O(nm\min(n,m))\le O(nm\sqrt{nm})$ 了，能不能再给力一点。

第二部分已经尽善尽美了，感觉很难优化。但是第一部分还很原始，很暴力，能不能在这上面继续做点手脚？

像这种看起来很难优化的问题，经常考虑使用 bitset 优化，也就是上一点压位高精。思考一下怎么加速求出所有 $f(i,j)$ 的值。

固定一个 $i$，看看能不能对每一个 $j$ 求出 $f(i,j)$。

发现容易求出 $m$ 个 bitset 数组 $B_x$ 表示第 $x$ 张图中，与 $i$ 联通的点。即 $B_{x,j}=1$ 表示图 $x$ 中 $i,j$ 联通。

把所有的 $B$ 写下来，构成一个矩阵。我们想对矩阵的每一列求和，第 $j$ 列的元素和便是 $f(i,j)$。

如果能将矩阵转置，再对每一行求出 popcount 就可得到答案。

考虑 bitset 优化矩阵装置，那么其实也是简单的，对于一个边长都是 $2$ 的整数幂 $n=2^k$ 的方阵，将其等分四份：

$
\begin{bmatrix}
A & B\\
C & D\\
\end{bmatrix}
$

利用位运算可以在 $O(\frac{n^2}{\omega})$ 复杂度内将它变成：

$
\begin{bmatrix}
A & C\\
B & D\\
\end{bmatrix}
$

然后递归这个操作，并且逐行考虑时操作全部**并行**，即可以 $O(\frac{n^2 \log n}{\omega})$ 内转置矩阵了。

但其实我们没有将原矩阵全部转置的必要，换句话说就是问题比全局转置弱一点，只需要把行列按照 $\omega$ 个数字分块，对每一个 $O(\omega\times \omega)$ 的子矩阵施加转置即可计算答案。复杂度是 $O(\frac{nm\log\omega}{\omega})$ 的。

于是乘上外面枚举 $i$ 的复杂度，第一部分优化到了 $O(\frac{n^2m\log \omega} {\omega})$。

不过看起来空间有一点爆，不过其实可以一次只处理 $\omega$ 张图，这样空间复杂度就保持在 $O(nm)$。

于是复杂度为 $O(nm\min(m,\frac{n\log \omega}{\omega}))\le O((nm)^{\frac{3}{2}}\sqrt{\frac{\log\omega}{\omega}})$。

代码偷懒了，虚树没写线性，而且写得很长，不建议看。

```cpp
#include<bits/stdc++.h>
#define mod 998244353
#define int long long
using namespace std;
int n,m,A,B,C;
struct DSU{
    vector<int> fa;
    void init(int n){
        fa.resize(n+1);
        for(int i=1;i<=n;i++) fa[i]=i;
    }
    int find(int x){
        if(x==fa[x]) return x;
        return fa[x]=find(fa[x]);
    }
    void merge(int x,int y){
        x=find(x),y=find(y);
        fa[x]=y;
    }
}D[100105];
vector<int> e[100005];
int fa[100005],siz[100005],dep[100005],son[100005];
int top[100005],dfn[100005],Dn;
void dfs1(int now,int F){
    fa[now]=F;
    siz[now]=1;
    dep[now]=dep[F]+1;
    for(int u:e[now]){
        if(u==F) continue;
        dfs1(u,now);
        siz[now]+=siz[u];
        if(siz[u]>siz[son[now]]) son[now]=u;
    }
}
void dfs2(int now,int TOP){
    top[now]=TOP;dfn[now]=++Dn;
    if(son[now]) dfs2(son[now],TOP);
    for(int u:e[now]){
        if(u==fa[now]||u==son[now]) continue;
        dfs2(u,u);
    }
}
int lca(int x,int y){
    while(top[x]!=top[y]){
        if(dep[top[x]]<dep[top[y]]) swap(x,y);
        x=fa[top[x]];
    }if(dep[x]<dep[y]) return x;
    return y;
}
int ans[100005];

int f[2005][2005];
#define ull unsigned long long
#define popcount __builtin_popcountll
ull T1[8],T2[8];
void init(){
	for(int i=0;i<6;i++){
		for(int j=0;j<64;j++){
			if((j>>i)&1) T1[i]|=1ULL<<j;
			else T2[i]|=1ULL<<j;
		}
	}
}
ull b[64][2005][2005/64+3];
ull c[64];
void solve1(){
    static int g[100005];
    for(int x=0;x<=m;x++){
        g[x]=A*x%mod*x%mod+B*x%mod+C;
        g[x]%=mod;
    }
    int M=m;
    while(m%64) m++;
    auto trans=[](){
        for(int j=5;~j;j--){
			int s=1<<j;
			for(int C=0;C<64;C++){
				if((C>>j)&1){
					C+=1<<j;
					if(C>=64) break;
				}
				int a=C,b=a+s;
				ull Ga=c[a],Gb=c[b];
				c[a]=(Ga&T2[j])^((Gb&T2[j])<<s);
				c[b]=(Gb&T1[j])^((Ga&T1[j])>>s);
			}
		}
        return ;
    };
    for(int t=0;t<m/64;t++){
        memset(b,0,sizeof(b));
        for(int i=t*64+1,Bid=0;i<=(t+1)*64;i++,Bid++){
            if(i>M) continue;
            for(int j=1;j<=n;j++){
                b[Bid][D[i].find(j)][(j-1)/64]|=1ull<<((j-1)%64);
            }
        }
        for(int i=1;i<=n;i++){
            for(int j=0,pid=1;j<(n-1)/64+1;j++,pid+=64){
                if(pid+64<i) continue;
                for(int k=0,Gid=64*t+1;k<64;k++,Gid++){
                    if(Gid>M) c[k]=0;
                    else c[k]=b[k][D[Gid].find(i)][j];
                }trans();
                for(int k=pid;k<pid+64;k++){
                    if(k>n) break;
                    f[i][k]+=popcount(c[k-pid]);
                }
            }
        }
    }
    for(int i=1;i<=n;i++){
        for(int j=i+1;j<=n;j++){
            int F=lca(i,j);
            ans[F]+=g[f[i][j]];
        }
    }
    for(int i=1;i<=n;i++) ans[i]=ans[i]*2;
    for(int i=1;i<=n;i++) ans[i]=(ans[i]+g[M])%mod;
}
void dfs_calc1(int now){
    int cnt=siz[now]*siz[now];
    for(int u:e[now]){
        if(u==fa[now]) continue;
        cnt-=siz[u]*siz[u];
        dfs_calc1(u);
    }
    cnt%=mod;
    ans[now]+=C*cnt%mod;
}
void calc1(){dfs_calc1(1);}
vector<int> V;int val[100005],cnt[100005];
void build(vector<int> vec,int ti){
    sort(vec.begin(),vec.end(),[](int x,int y){
        return dfn[x]<dfn[y];
    });
    for(int i=0;i<vec.size();i++){
        V.push_back(vec[i]);val[vec[i]]=1;
        if(i) V.push_back(lca(vec[i],vec[i-1]));
    }
    sort(V.begin(),V.end(),[](int x,int y){
        return dfn[x]<dfn[y];
    });
    V.erase(unique(V.begin(),V.end()),V.end());
    for(int i=V.size()-1;i;i--){
        int fa=lca(V[i],V[i-1]);int now=V[i];
        val[fa]+=val[now];cnt[fa]-=val[now]*val[now];
        cnt[now]+=val[now]*val[now];
        ans[now]+=ti*cnt[now]%mod;
    }
    cnt[V[0]]+=val[V[0]]*val[V[0]];
    ans[V[0]]+=ti*cnt[V[0]]%mod;
}
void clear(){
    for(int u:V) val[u]=cnt[u]=0;
    V.clear();
}
vector<int> vec[100005];
void calc2(int AB){
    for(int i=1;i<=m;i++){
        for(int j=1;j<=n;j++){
            vec[D[i].find(j)].push_back(j);
        }
        for(int j=1;j<=n;j++){
            if(vec[j].size()==0) continue;
            build(vec[j],AB);
            clear();
        }
        for(int j=1;j<=n;j++) vec[j].clear();
    }
}
void calc3(int A2){
    for(int i=1;i<=m;i++){
        for(int j=i+1;j<=m;j++){
            vector<pair<int,int> > vec;
            for(int k=1;k<=n;k++){
                vec.push_back({(n+1)*D[i].find(k)+D[j].find(k),k});
            }sort(vec.begin(),vec.end());
            for(int i=0;i<vec.size();i++){
                int j=i;
                while(j+1<vec.size()&&vec[j+1].first==vec[i].first) j++;
                vector<int> Point;
                for(int k=i;k<=j;k++) Point.push_back(vec[k].second);
                build(Point,A2);
                clear();
                i=j;
            }
        }
    }
}
void solve2(){
    calc1();
    calc2((A+B)%mod);
    calc3(A*2%mod);
    for(int i=1;i<=n;i++) ans[i]%=mod;
}
signed main(){
    init();
    ios::sync_with_stdio(0);
    cin.tie(0); cout.tie(0);
    cin>>n>>m>>A>>B>>C;
    for(int i=1;i<=m;i++){
        D[i].init(n);
        int k;cin>>k;
        while(k--){
            int x,y;cin>>x>>y;
            D[i].merge(x,y);
        }
    }
    for(int i=1;i<n;i++){
        int x,y;cin>>x>>y;
        e[x].push_back(y),e[y].push_back(x);
    }
    dfs1(1,1);
    dfs2(1,1);
    if(n<=2000){
        solve1();
    }else solve2();

    int Ans=1;
    for(int i=1;i<=n;i++) Ans=Ans*ans[i]%mod;
    Ans=(Ans%mod+mod)%mod;
    cout<<Ans<<'\n';
}
```
