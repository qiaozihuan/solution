对于一条树上的路径，我们发现按照 dfs 序递增来走是最优的。

因为 dfs 序就是 dfs 的顺序，对于每一个点，如果不递增来走的话，会多走一部分重复路径，即最小值一定是建立在 dfs 序递增来走的。

于是我们考虑如何维护新加入的点，我们维护关于 dfs 序的平衡树，查询前驱和后驱，就可以得到新加入的点所连接的两点,就可以维护最小值。

容易发现删除同理。

还有部分细节代码里说。

## Code 

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;

inline int read() {
	int x=0,f=1;
	char ch=getchar();
	while (ch<'0'||ch>'9') {
		if (ch=='-') f=-1;
		ch=getchar();
	}
	while (ch>='0'&& ch<='9') {
		x=x*10+ch-48;
		ch=getchar();
	}
	return x*f;
}
const int maxn = 1e5 + 10,inf = 1e18;
int n,m;
struct treap {
	int s[maxn][2],p[maxn],c[maxn],val[maxn],siz[maxn];
	int cnt,root; 
	inline void up(int &x){
		siz[x]=siz[s[x][0]]+siz[s[x][1]]+1; 
	}
	int newnode(int x){
		val[++cnt] = x;
		p[cnt] = rand();
		c[cnt] = 1;
		siz[cnt] = 1;
		return cnt;
	}
	inline void rotate(int &x,int opr){
	    int y=s[x][opr];
		s[x][opr]=s[y][!opr];
		s[y][!opr]=x;
		up(x),up(y),x=y;	
	} 
	void ins(int &x,int v){
    	if(!x){
			x=++cnt;
			siz[x]=1;
			val[x]=v;
			p[x]=rand();
			return ;
		}
    	siz[x]++;
    	if(v<=val[x]){
			ins(s[x][0],v);
			if(p[s[x][0]]<p[x])
				rotate(x,0);
		}
   		else{
			ins(s[x][1],v);
			if(p[s[x][1]]<p[x])
				rotate(x,1);
		}
	}	
	void del(int &x,int v){
    	if(val[x]==v){
        	if(s[x][0]*s[x][1]==0){
				x=s[x][0]+s[x][1];
				return ;
			}
        	if(p[s[x][0]]>p[s[x][1]]){
				rotate(x,1);
				del(s[x][0],v);
			}
        	else {
				rotate(x,0);
				del(s[x][1],v);
			}
    	}
    	else if(val[x]>v) del(s[x][0],v);
    	else del(s[x][1],v);
    	up(x);
	}
	int getrank(int x,int k){
    	if(!x)return 0;
    	if(val[x]>=k) return getrank(s[x][0],k);
    	return getrank(s[x][1],k)+siz[s[x][0]]+1;
	}
	int find(int x,int v){
    	if(siz[s[x][0]]==v-1) return val[x];
    	if(siz[s[x][0]]>=v) return find(s[x][0],v);
    	return find(s[x][1],v-siz[s[x][0]]-1);
	}
	int pre(int x,int v){
    	if(!x) return -inf;
    	if(val[x]<v) return max(val[x],pre(s[x][1],v));
    	else return pre(s[x][0],v);
	}
	int suf(int x,int v){
    	if(!x) return inf;
    	if(val[x]>v) return min(val[x],suf(s[x][0],v));
    	else return suf(s[x][1],v);
	}
}t;
//使用的是有旋treap
struct node{
	int v,w;
};
vector<node> e[maxn];
int f[maxn][20],dep[maxn],dis[maxn],in[maxn],rev[maxn],vis[maxn],dfn;
void dfs(int u,int fa){
	in[u]=++dfn;
	rev[dfn]=u;
	f[u][0]=fa;
	for (node x : e[u]){
		int v=x.v,w=x.w;
		if (v==fa) continue;
		dep[v]=dep[u]+1;
		dis[v]=dis[u]+w;	
		dfs(v,u);
	}
}
int lca(int a, int b) {
    if (dep[a] < dep[b])
        swap(a, b);
    for (int i = 19; i >= 0; i--) {
        if (dep[f[a][i]] >= dep[b]) {
            a = f[a][i];
        }
    }
    if (a == b)
        return b;
    for (int i = 19; i >= 0; i--) {
        if (f[a][i] != f[b][i]) {
            a = f[a][i];
            b = f[b][i];
        }
    }
    return f[a][0];
}
int dist(int u,int v){
	return dis[u]+dis[v]-2*dis[lca(u,v)];
}
signed main(){
    n=read();
    for (int i=1;i<=n-1;i++){
    	int u=read(),v=read(),w=read();
    	e[u].push_back({v,w});
    	e[v].push_back({u,w});
	}
	m=read();
	dfs(1,0);
	for (int j=1;j<=19;j++){
	    for (int i=1;i<=n;i++){
	        f[i][j]=f[f[i][j-1]][j-1];
	    }
	}
	int ans=0,flag=0;
	while (m--){
		char opr;
		cin >> opr;
		if (opr=='+'){
			int x=read(),pre,suf;
			t.ins(t.root,in[x]);	
			pre=t.pre(t.root,in[x]);
			suf=t.suf(t.root,in[x]);
			if (pre==-inf){ //无解情况，这样就连接到dfs序最大的那个点，其他同理
				pre=t.pre(t.root,inf);
			}
			if (suf==inf){
				suf=t.suf(t.root,-inf);
			}		
			pre = rev[pre];
			suf = rev[suf];
			int add = dist(pre,x)+dist(x,suf)-dist(pre,suf);
			ans+=add;
		}
		else if(opr=='-'){
			int x=read(),pre,suf;	
			pre=t.pre(t.root,in[x]);
			suf=t.suf(t.root,in[x]);
			if (pre==-inf){
				pre=t.pre(t.root,inf);
			}
			if (suf==inf){
				suf=t.suf(t.root,-inf);
			}		
			t.del(t.root,in[x]);//放到查询后删除是因为防止平衡树为空，造成RE，这个不影响答案
			pre = rev[pre];
			suf = rev[suf];
			int add = dist(pre,x)+dist(x,suf)-dist(pre,suf);
			ans-=add;
		}
		else if (opr=='?'){
			cout << ans/2 << "\n"; 	//插入的点的两端都被算了两遍
		}
	}
}
```
