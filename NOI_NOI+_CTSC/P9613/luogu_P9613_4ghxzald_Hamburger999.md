先对 $S_1,S_2,\cdots,S_K$ 建立 AC 自动机。

设 $f_{i,j}$ 为当前考虑到第 $i$ 个字符，到达了 AC 自动机的节点 $j$ 的方案数，

注意：如果 $j$ 是 fail 树上某个对应 $S_i$ 的节点的后代，则不能经过。

转移为 $f_{i+1,\operatorname{trans}(j,c)} \gets f_{i,j}$。其中 $\operatorname{trans}$ 为转移函数。答案为 $\sum_{j} f_{N,j}$。

由于 AC 自动机的总结点数 $T \le \sum\limits_{i=1}^{n} {S_i} \le 100$，我们可以将上面的式子矩阵加速。这样时间复杂度从 $O(T^2N)$ 优化到了 $O(T^3\log N)$。可以通过。

```cpp
#include<bits/stdc++.h>
#define N 110
#define p 1000000007
#define rep(i,l,r) for(int i=l;i<=r;i++)
using namespace std;
int tr[N][26],cnt[N],len[N],fail[N],ban[N],n,k,idx=1;
string s[N]; vector<int> sf[N];
void insert(int k){ int pos=1;
	for(char ch:s[k]){ int x=ch-'a';
		if(!tr[pos][x]) tr[pos][x]=++idx; pos=tr[pos][x];
	} ban[pos]=1;
}
void getfail(){
	rep(i,0,25) tr[0][i]=1;	queue<int> q; q.push(1);
	while(!q.empty()){ int u=q.front(); q.pop();
		rep(i,0,25){
			if(tr[u][i]) fail[tr[u][i]]=tr[fail[u]][i],q.push(tr[u][i]),ban[tr[u][i]]|=ban[fail[tr[u][i]]];
			else tr[u][i]=tr[fail[u]][i];
		}
	}
}
void query(string s){int u=1; for(char ch:s) u=tr[u][ch-'a'],cnt[u]++;}
void dfs(int s){for(int i:sf[s]) dfs(i),cnt[s]+=cnt[i];}
struct matrix{
    int e[N][N];
    matrix(){memset(e,0,sizeof(e));}
    int* operator[](int x){return e[x];}
};
matrix operator*(matrix x,matrix y){
    matrix z;
    rep(k,1,idx) rep(i,1,idx) rep(j,1,idx) z[i][j]=(z[i][j]+1ll*x[i][k]*y[k][j]%p)%p;
    return z;
}
matrix ksm(matrix x,int y){
    if(y==1) return x; matrix z=ksm(x,y>>1);
    z=z*z; return y&1?z*x:z;
}
int main(){
	cin>>n>>k; rep(i,1,k) cin>>len[i]>>s[i],insert(i); getfail(); matrix f;
    rep(i,1,idx) if(!ban[i]) rep(j,0,25) if(tr[i][j]&&!ban[tr[i][j]]) f[i][tr[i][j]]++;
    f=ksm(f,n); int ans=0; rep(i,1,idx) ans=(ans+f[1][i])%p;
    return cout<<ans<<endl,0;
}

```
