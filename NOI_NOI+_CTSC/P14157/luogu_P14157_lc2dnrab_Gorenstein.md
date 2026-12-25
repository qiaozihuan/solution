设 $f_{x,j}$ 表示染完 $x$ 子树中那些距离 $x$ 为 $j$ 的点的最小花费，则要想对 $x$ 完成这个任务，要么对它所有子结点 $y$ 染完距 $y$ 为 $j-1$ 的点，要么直接在 $x$ 到根的链上选某一个点染色。因而转移显然是

$$
f_{x,j}=\min\left\{\sum_{y\in\operatorname{son}(x)}f_{y,j-1},a_{j},a_{j+1},\cdots,a_{j+\operatorname{dep}(x)-1}\right\},
$$

长剖优化即可。

```cpp
void dfs1(ll x,ll fa){
	mxd[x]=d[x]=d[fa]+1;
	for(ll i=head[x];i;i=nxt[i]){
		ll y=ver[i];
		if(y==fa)continue;
		dfs1(y,x);
		if(mxd[y]>mxd[son[x]])son[x]=y,mxd[x]=mxd[y];
	}
}
void dfs2(ll x,ll fa){
	id[x]=++num;
	if(son[x])dfs2(son[x],x);
	for(ll i=head[x];i;i=nxt[i])
		if(ver[i]^fa&&ver[i]^son[x])dfs2(ver[i],x);
}
void dfs3(ll x,ll fa){
	f[id[x]]=ask(1,1,d[x]);
	if(son[x])dfs3(son[x],x);
	for(ll i=head[x];i;i=nxt[i]){
		ll y=ver[i];
		if(y==fa||y==son[x])continue;
		dfs3(y,x);
		for(ll j=1;j<=mxd[y]-d[x];j++)
			f[id[x]+j]=min(f[id[x]+j]+f[id[y]+j-1],ask(1,j+1,j+d[x]));
	}
}
void work(){
	n=read(),num=ans=0;	
	for(ll i=1;i<=n;i++)head[i]=son[i]=f[i]=0;
	for(ll i=1;i<=n;i++)a[i]=read();
	for(ll i=1,x,y;i<n;i++)x=read(),y=read(),add(x,y),add(y,x);
	build(1,1,n),dfs1(1,0),dfs2(1,0),dfs3(1,0);
	for(ll i=0;i<mxd[1];i++)ans+=f[id[1]+i];
	printf("%lld\n",ans);
}
```
