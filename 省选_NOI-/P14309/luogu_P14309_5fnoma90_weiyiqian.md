考虑在链上模拟题目中选择 $u,v$ 令 $r$ 增加 $dis(u,v)$ 的操作过程。当 $\sum_{i=1}^n c_i$ 为偶数时，容易发现一定是依次选择相邻的 $c_u=c_v=1$，这启发我们在树上尽量选取比较接近的 $u,v$。

令 $f_i=\sum_{u\in tree(i)}c_u$。

我们有两个贪心的性质：

1. 对于以 $u$ 为根的子树，若以 $son_u$ 为根的子树 $c_i=1$ 的点能选完就选完（$f_{son_u}$ 为偶数）。
2. 对于以 $u$ 为根的子树，若以 $son_u$ 为根的子树 $c_i=1$ 的点不能选完（$f_{son_u}$ 为奇数），则会留一个点和子树外的点匹配，此时该点一定会对答案有 $w(u,son_u)$ 的贡献。

根据以上两个性质，若不进行交换操作，在 $f_1$ 为偶数的情况下我们就能得出答案 $\sum_{u=1}^n \sum_{f_{son_u}\bmod 2=1}w(u,son_u)$。

考虑有交换操作怎么解决。若选择的两个点 $c_u=c_v$ 是没有意义的，所以一定是选择 $c_u\neq c_v$。实际上这个操作的实质就是选择一个权值为 1 的点和一个权值为 0 的点并把他们取反。

又注意到 $f_1$ 为奇数时实际上是选一个权值为 1 的点并把它取反变为 $f_i$ 为偶数的情况。

综上所述，可以考虑用 dp 来做，用 $f_{u,x,y}$ 表示以 $u$ 为根的子树中取反了 $x$ 个权值为 1 的点，$y$ 个权值为 0 的点。

由于转移时是求子树贡献和，所以在枚举儿子进行转移时可以将 $f_{u,x,y}$ 看成是前缀贡献和，每次 $O(1)$ 加上当前子树贡献即可。

代码：
```cpp
#include<bits/stdc++.h>
#define LL long long
using namespace std;
const int N=1e6+10;
int n,c[N],sz[N];
LL f[N][3][2],g[3][2];
struct node{
	int v,w;
};
vector<node> e[N];
void dfs1(int u,int fa){
	sz[u]=c[u];
    for(int x=0;x<=2;x++){
        for(int y=0;y<=1;y++){
            f[u][x][y]=1e18;
        }
    }
    f[u][0][0]=0;
    if(c[u]) f[u][1][0]=0;
    else f[u][0][1]=0;
	for(node i:e[u]){
		if(i.v==fa) continue;
		dfs1(i.v,u);
		sz[u]+=sz[i.v];
        for(int x=0;x<=2;x++){
            for(int y=0;y<=1;y++){
                g[x][y]=1e18;
            }
        }
        for(int p1=0;p1<=2;p1++){
            for(int q1=0;q1<=1;q1++){
                for(int p2=0;p2<=2-p1;p2++){
                    for(int q2=0;q2<=1-q1;q2++){
                        int x=p1+p2,y=q1+q2;
                        g[x][y]=min(g[x][y],f[u][p1][q1]+f[i.v][p2][q2]+i.w*(sz[i.v]+p2+q2&1));
                    }
                }
            }
        }
        memcpy(f[u],g,sizeof g);
	}
}
int main(){
	cin>>n;
	for(int i=1;i<=n;i++) cin>>c[i];
	int u,v,w;
	for(int i=1;i<n;i++) cin>>u>>v>>w,e[u].push_back({v,w}),e[v].push_back({u,w});
	dfs1(1,-1);
	if(sz[1]&1) cout<<min(f[1][2][1],f[1][1][0]);
    else cout<<min(f[1][1][1],f[1][0][0]);
	return 0;
}
```
