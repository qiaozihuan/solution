一道比较高级的图论建模题。

首先考虑隔板的意义，如果 $(a,b)$ 和 $(c,d)$ 间有一个高位 $h$ 的隔板，则满足 $(a,b)$ 和 $(c,d)$ 的水量都小于等于 $h$。当然不是小于等于 $h$ 都可以取到。

考虑将 $(a,b)$ 和 $(c,d)$ 之间的隔板建成 $((a,b),(c,d))$ 无向边。边权为高度。

然后就变成了两个点之间的高度最大值，等同于之间所有路径的最大边最小值。

考虑这个定义非常像瓶颈路的定义。所以可以想到最小生成树。

当然也可以严格证明只有最小生成树才对答案有影响。

两个点，如果有一条高度大于树边高度的边，则还是无法达到这个高度，因为在树边会溢出来。

然后考虑计算答案。设 $f(x)$ 为 $x$ 所在连通块的答案。$h(x)$ 为其最高高度。

然后合并 $u,v$ 时若边权为 $w$，两边水位可以上涨 $w-h(u),w-h(v)$，方案也就增加这么多。

所以有 $f(u)=(f(u)+w-h(u))(f(v)+w-h(v))$。

最后记得 $H$ 的存在还可以涨一点。

做完了。时间复杂度 $O(nm\log nm)$。难度建议评蓝。

```cpp
#define t(i,j) (((i)-1)*m+(j))

struct edge{
	int u,v,w;
	bool operator<(const edge &x) const {
		return w<x.w;
	}
} g[N<<1];
int tot;

int fa[N],ans[N],h[N];

int find(int x){
	return fa[x]==x?x:fa[x]=find(fa[x]);
}

int n,m,hh;

void merge(int x,int y,int z){
	fa[y]=x;
	ans[x]=(ans[x]-h[x]+z)*(ans[y]-h[y]+z)%MOD;
	h[x]=z;
}

signed main(){
	cin>>n>>m>>hh;
	for(int i=1;i<=n;i++){
		for(int j=1;j<m;j++){
			int v;cin>>v;
			g[++tot]={t(i,j),t(i,j+1),v};
		}
	}
	for(int i=1;i<n;i++){
		for(int j=1;j<=m;j++){
			int v;cin>>v;
			g[++tot]={t(i,j),t(i+1,j),v};
		}
	}
	sort(g+1,g+tot+1);
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			fa[t(i,j)]=t(i,j);
			ans[t(i,j)]=1;
		}
	}
	int cnt=0;
	for(int i=1;i<=tot;i++){
		int u=g[i].u,v=g[i].v,w=g[i].w;
		int fu=find(u),fv=find(v);
		if(fu==fv) continue;
		cnt++;
		merge(fu,fv,w);
		if(cnt == t(n,m)-1) break;
	}
	int rt=find(t(1,1));
	cout<<((ans[rt]-h[rt]+hh)%MOD)<<'\n';
	return 0;
}
```
