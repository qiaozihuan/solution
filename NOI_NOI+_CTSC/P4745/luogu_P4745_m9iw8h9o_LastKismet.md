（后文 $a_x=1$ 表示单次代价，非 $1$ 也是可做的。）

首先容易得到 $f_x=a_x+\deg_x^{-1}\sum_y\min(f_x,f_y)$，这个 $\min$ 显然很不好处理，我们放缩一下，加入钦定 $S$ 中的 $y$ 取 $f_y$，则可得：
$$
f_x=\frac{\deg_xa_x+\sum_{y\in S}f_y}{|S|}
$$
但转移顺序难以处理，一个直觉是按 $f$ 升序确定，我们需要证明不会出现 $f_v$ 在后续降到比 $f_u$ 小再反过来处理 $f_u$ 的情况，只需证明加入 $f_u$ 后 $f_v'$ 不会比 $f_u$ 小，后续加入的更大自然满足。

有 $f_v-f_v'=\frac{d_va_v+\sum f_y-f_u|S|}{|S|(|S|+1)}$，$f_v-f_u=\frac{d_va_v+\sum f_y-f_u|S|}{|S|}$，因而 $f_v-f_v'<f_v-f_u\implies f_v'>f_u$，得证。因此我们跑 dijkstra 即可，特判 $|S|=0$ 的情况剩下的用 $f_v-f_v'$ 的式子更新即可。

```cpp
const int N=3e5+5;

int n,m;
ll a[N],d[N],c[N];flt s[N],f[N];
bool vis[N];
vec<int> g[N];
lrheap<pair<flt,int>> pq;

void INIT(){}
void MAIN(){
	cin>>n>>m;
	rep(i,1,n)a[i]=1;
	rep(i,1,m){int u,v;cin>>u>>v;g[u].pub(v),g[v].pub(u);++d[u],++d[v];}
	pq.push(f[n],n);
	while(pq.size()){
		auto [v,x]=pq.top();pq.pop();
		if(vis[x])continue;vis[x]=1;
		for(auto y:g[x])if(!vis[y]){
			if(!c[y])c[y]=1,s[y]=f[x],f[y]=d[y]*a[y]+f[x],pq.push(f[y],y);
			else f[y]-=(d[y]*a[y]+s[y]-f[x]*c[y])/c[y]/(c[y]+1),++c[y],s[y]+=f[x],pq.push(f[y],y);
		}
	}
	cout<<f[1];
}
```
