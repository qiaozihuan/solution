我们要求 $\sum\limits_{i=1}^k\sum\limits_{j=1}^k dis(p_i,p_j)$，就不能只是求它，而应该转化为：

$$2\times(k-1)\times \sum\limits_{i=1}^kdep_{p_i}-2\times\sum\limits_{i=1}^k\sum\limits_{j=i+1}^kdep_{\textsf{LCA}(p_i,p_j)}$$

前面一项非常简单，后面一项可以考虑拆成每条边的贡献，即为 $p_i,p_j$ 到根的路径交的权值之和，每组点对的贡献在 $j$ 处统计，于是即为链加链求权值乘贡献之和，树剖/LCT 即可。

时间复杂度 $\mathcal{O}(n+k\log^2n)$。

```cpp
IV print(i64 x){
	if(x>9)print(x/10);
	putchar(x%10+'0');
}
const int maxn = 1e6+5;vector<pair<i64,i64> >g[maxn];
i64 n,k,dfn[maxn],low[maxn],top[maxn],fa[maxn],son[maxn],siz[maxn],dep[maxn],val[maxn],dft,ni[maxn];
IV dfs(i64 u,i64 F){
	siz[u]=1;fa[u]=F;
	for(auto[v,w]:g[u])if(v^F){
		dep[v]=dep[u]+w;val[v]=w;
		dfs(v,u);siz[u]+=siz[v];if(siz[son[u]]<siz[v])son[u]=v;
	}
}
IV dfs2(i64 u,i64 T){
	top[ni[dfn[u]=++dft]=u]=T;if(son[u])dfs2(son[u],T);
	for(auto[v,w]:g[u])if(!dfn[v])dfs2(v,v);low[u]=dft;
}
struct SGT{
	#define ls (o<<1)
	#define rs (o<<1|1)
	i64 tag[maxn*4],s1[maxn*4],sum[maxn*4];
	IV build(i64 o,i64 l,i64 r){
		if(l==r)return(void)(s1[o]=val[ni[l]]);
		i64 mid=l+r>>1;build(ls,l,mid);build(rs,mid+1,r);s1[o]=s1[ls]+s1[rs];
	}
	IV pushup(i64 o){sum[o]=sum[ls]+sum[rs];}
	IV givet(i64 o,i64 v){tag[o]+=v;sum[o]+=s1[o]*v;}
	IV pd(i64 o){if(!tag[o])return;givet(ls,tag[o]);givet(rs,tag[o]);tag[o]=0;}
	IV M(i64 o,i64 l,i64 r,i64 x,i64 y,i64 v){
		if(x<=l&&r<=y)return givet(o,v);if(r<x||l>y)return;pd(o);
		i64 mid=l+r>>1;M(ls,l,mid,x,y,v);M(rs,mid+1,r,x,y,v);pushup(o);
	}
	i64 Q(i64 o,i64 l,i64 r,i64 x,i64 y){
		if(x<=l&&r<=y)return sum[o];if(r<x||l>y)return 0;pd(o);
		i64 mid=l+r>>1;return Q(ls,l,mid,x,y)+Q(rs,mid+1,r,x,y);
	}
}sgt;
i64 s1,s2,cnt;
IV add(i64 x){
	s1+=dep[x];cnt++;
	for(;x;x=fa[top[x]]){
		s2+=sgt.Q(1,1,n,dfn[top[x]],dfn[x]);
		sgt.M(1,1,n,dfn[top[x]],dfn[x],1);
		// cout<<dfn[top[x]]<<' '<<dfn[x]<<endl;
	}
	// cout<<s1<<' '<<s2<<' '<<cnt<<endl;
}
i64 Q(){return 2*s1*(cnt-1)-s2*4;}
int main(){
	// freopen("1.in","r",stdin);
	// freopen("1.out","w",stdout);
	n=read();k=read();
	F(i,1,n-1){
		i64 u=read(),v=read(),w=read();
		g[u].push_back({v,w});g[v].push_back({u,w});
	}
	dfs(1,0);dfs2(1,1);
	// F(i,1,n)cout<<top[i]<<' ';puts("");
	sgt.build(1,1,n);add(1);
	while(k--)add(read()),print(Q()),puts("");
	return 0;
}//35mins
```
