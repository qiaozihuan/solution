众所周知，由于类似线段树的结构，Top Tree 可以不带脑子的维护树上大部分信息。

但是由于它要维持这样的结构，导致它没有支持链查询的一些比较好的性质，比如 Top Tree 上两个基簇的 LCA 并不是那两个点的 LCA，甚至可能根本不在两点间的路径上。这非常麻烦，导致单独用 Top Tree 结构求一个 LCA 长这样：

```cpp
int lca(int u,int v){
	int ur=u,vr=v;
	if(hs[u])u=hs[u];
	if(hs[v])v=hs[v];
	int x=ps[u],y=ps[v];
	while(x!=y){
		if(tr[x].siz>tr[y].siz)swap(x,y),swap(ur,vr);
		x=pre[x];
		if(tr[ls[x]].tp==tr[rs[x]].tp)ur=tr[x].tp;
	}
	int res=siz[ur]<siz[vr]?vr:ur;
	return res;
}
```

可以发现，由于重链上 `compress` 按重量平衡分治合并，顺序并不是从下往上，我们无法在下一次 `rake` 或者求出 LCA 之前判断这个簇是否应该被统计到答案中。

为此我们有两种解决方法：

1. 维护两组指针，一组直接跳找 LCA；另一组维护已经确定要统计的簇，当 `rake` 时推进一段。
2. 拿别的方法求出 LCA，再拆成两条深度单调的链算。

由于本题中有大量树上距离计算，我们加上一个 $O(n\log n)-O(1)$ LCA 并使用第二种方式查询。

回到题面，我们称**启用**状态的叶子为**关键点**，那么题目中的路径长度相当于求 $u$ 到一个关键点再从那个关键点到 $v$ 的路径长度，这显然等价于树上 $u$ 与 $v$ 的距离加上从 $u$ 到 $v$ 的路径上某点往返一个关键点，即我们需要求树上一条路径到最近关键点的距离。

我们在一个簇中维护以下信息：
```cpp
struct dat{
	int siz,len;
  int tp,bt;//两个界点
  int ml,tpl,btl;//内点（不包括上界点）中的关键点到簇路径/上界点/下界点的最短距离
};
```

合并也是简单的：

```cpp
dat rake(dat x,dat y){
	dat z;
	z.siz=x.siz+y.siz;
	z.tp=x.tp,z.bt=x.bt,z.len=x.len;
	z.ml=min(x.ml,y.tpl);
	z.tpl=min(x.tpl,y.tpl),z.btl=min(x.btl,y.tpl+x.len);
	return z;
}
dat compess(dat x,dat y){
	dat z;
	z.siz=x.siz+y.siz;
	z.tp=x.tp,z.bt=y.bt,z.len=x.len+y.len;
	z.ml=min(x.ml,y.ml);
	z.tpl=min(x.tpl,y.tpl+x.len),z.btl=min(x.btl+y.len,y.btl);
	return z;
}
```

查询拆成两段：$u\rarr \text{lca}$、$v\rarr \text{lca}$。

**自底向上**跳 Top Tree 上 $u$ 代表基簇的父亲，跳到某个簇表示我们已经统计完成了该簇内点的答案。因此，我们每次都要加入 Top Tree 上兄弟节点的信息。

由于要求树上所有关键点，所以我们更新答案时要根据这个簇的簇路径是否在查询路径上分两类：在查询路径上的直接用 `ml` 更新答案；不在查询路径上的就从该次合并的界点断开两部分计算（簇内到界点的距离+界点到查询路径的距离）。

```cpp
for(;p&&dep[tr[p].tp]>=dep[f]/*保证上界在路径内*/;s=p,p=pre[p]){
	if(tr[ls[p]].tp==tr[rs[p]].tp){//rake，一定在外
		if(s==rs[p])ans=min(ans,tr[ls[p]].tpl);
		else ans=min(ans,tr[rs[p]].tpl);
	}
	else{
		if(s==rs[p])ans=min(ans,tr[ls[p]].ml);//上方，路径内
		else ans=min(ans,tr[rs[p]].tpl+dis(u,f,tr[rs[p]].tp));//下方，路径外
	}
}
```
由于 Top Tree 的合并方式，路径上 / 路径外的分界线可能不在 Top Tree 上 $u$ 基簇的祖先上，故我们需要在 Top Tree 查询路径上包含 $\text{lca}$ 的簇处截断往下递归做类似线段树的查询。具体地可以用深度标识查询区间，**注意维护的是边而不是点，所以边界条件与常规线段树略有不同**：

```cpp
int trun(int p,int x,int y){
	if(y<=dep[tr[p].tp]||dep[tr[p].bt]<=x)return 1e9;
	if(x<=dep[tr[p].tp]&&dep[tr[p].bt]<=y)return tr[p].ml;
	int mid=dep[tr[ls[p]].bt];
	int res=1e9;
	if(x<mid)res=min(res,trun(ls[p],x,y));
	if(mid<y)res=min(res,trun(rs[p],x,y));
	return res;
}
```
别忘了还有 LCA 上方的点也有贡献，这部分由于合并时界点不在查询路径上，细节有所不同：
```cpp
for(;p;s=p,p=pre[p]){
	if(tr[ls[p]].tp==tr[rs[p]].tp){
			if(s==rs[p])ans=min(ans,tr[ls[p]].tpl+dis(u,f,tr[ls[p]].tp));
		else ans=min(ans,tr[rs[p]].tpl+dis(u,f,tr[rs[p]].tp));
		}
	else{
		if(s==rs[p])ans=min(ans,tr[ls[p]].btl+dis(u,f,tr[ls[p]].bt));
		else ans=min(ans,tr[rs[p]].tpl+dis(u,f,tr[rs[p]].tp));
	}
}
```

把这些分讨拼起来，恭喜你通过背 Top Tree 模板成功抛弃大脑以一只 $\log$ 的复杂度解决了这道题。

小提示：

- 由于 $\min$ 可以重复算，你可以把三部分塞到一个 `query` 中让它算两边第三部分而不影响正确性。

- $n\ge 3$ 所以至少存在一个不是叶子的点作为根（不难发现这个写法的 `trunc` 在根是关键点的时候可能会炸掉）。
