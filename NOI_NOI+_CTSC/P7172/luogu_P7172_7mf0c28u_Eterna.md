首先考虑缩二度点（非根），那么树上只剩下 $\mathcal{O}(n)$ 个结点。在这个树上查询 $\mathrm{LCA}$ 是简单的。等价表述是保留所有叶子构成的虚树。

判掉两个询问点 $x,y$ 有祖先关系情况，只用考虑将 $x,y$ 分别映射到其上方的第一个虚树结点即可。

考虑如何维护这个映射即可。自下而上的扫描，维护这一层每个结点所映射的虚树结点编号。遇见上一层的特殊点时，会将它的两个儿子合并为一个新的结点编号，其余结点不变。由于强制在线，需要使用主席树维护。

时间复杂度为 $\mathcal{O}\big((n+q)\log n\big)$。比较关键的部分：

```cpp
struct node{
	int ls,rs,siz,val;
}t[N<<5];
inline void U(int &id,int k,int l,int r,int x,int u){
	t[id=++tot]=t[k];
	if(l==r)return t[id].siz=(u>0),t[id].val=u,void();int mid=l+r>>1;
	x<=mid?U(t[id].ls,t[k].ls,l,mid,x,u):U(t[id].rs,t[k].rs,mid+1,r,x,u);
	t[id].siz=t[t[id].ls].siz+t[t[id].rs].siz;
}
inline int kth(int id,int l,int r,int k,int op){
	if(l==r)return op?t[id].val:l;int mid=l+r>>1;
	return t[t[id].ls].siz>=k?kth(t[id].ls,l,mid,k,op):
	kth(t[id].rs,mid+1,r,k-t[t[id].ls].siz,op);
}

for(int i=1;i<=n;++i)a[i]=rd-i*(i-1)/2;
for(int i=1;i<=d;++i)U(rt[d],rt[d],1,d,i,++cnt);
for(int i=n;i;--i){
	int x=kth(rt[i+1],1,d,a[i],0),y=kth(rt[i+1],1,d,a[i]+1,0),
	X=kth(rt[i+1],1,d,a[i],1),Y=kth(rt[i+1],1,d,a[i]+1,1);
	rv[++cnt]=a[i]+i*(i-1)/2,v[cnt].push_back(X),v[cnt].push_back(Y),
	U(rt[i],rt[i+1],1,d,x,0),U(rt[i],rt[i],1,d,y,cnt);
}
```
