## 题意
有 $n$ 个编号 $1$ 至 $n$ 的点，对于每个点分别维护一个区间 $[1,m]$。输入 $k$ 条形如 $(d,l,r)$ 的关系，每条关系包含 $r-l+1$ 条边 $(P-d,P)$，其中 $P \in [l,r]$。被边连接的两个点区间状态相同。

进行Q个操作：

- 操作 1：标记点 $P$ 的区间 $[l,r]$ 中的所有元素。
- 操作 2：撤销之前某个操作 1（不会多次撤销同一个操作）。
- 操作 3：查询点 $P$ 的区间 $[l,r]$ 内的所有元素是否都被标记。

## 思路
注意到题目中的重要信息：
> 保证 $\forall p \in [1,n]$，最多存在一组关系使得 $l \leq p \leq r$
 。

也就是说，**$[1,n]$ 上的任意一点只被一个输入的 $[l,r]$ 覆盖。** 

从上面的信息可以得出同一个强连通分量中的点构成一棵树。下面简要给出证明。

把边看作有向边（尽管事实上是无向的），从小编号指向大编号，那么所有点的入度都来自其左边，出度指向其右边。注意到一个点 $P$ 只能同时位于一个关系的区间内，所以入边只有一条 $(P-d_i,P)$，而出边可以有多条。此时令 $P-d_i$ 为 $P$ 的父结点，则每个点的父亲唯一，从而得证。

根据这一性质，我们可以先将 $k$ 条关系按 $[l,r]$ 升序排序。在查询点 $i$ 的根时，从大到小遍历关系，如果 $P$ 位于关系 $i$ 的 $[l_i,r_i]$ 中则向左跳 $d_i$ 个点。

值得注意的是，一个点在同一个 $[l_i,r_i]$ 中可能要跳多次才能跳出当前区间（如关系 $(2,3,9)$，若从 $8$ 出发要经过 $8-6-4-2$ 才能跳出该区间）。考虑 **把连续多次的减 $d_i$ 转化为除法**，设当前点位置为 $P$，当前遍历到关系 $i$，则在该区间中跳到跳出为止时的位置 $P'$ 可以表示为
$$P' = P - \lceil (P - l_i + 1)/d_i \rceil \times d_i$$
即原来位置减去向左跳的次数乘以跳一次的距离。

所有处于同一个强连通分量中的点状态相同，不难想到将该强连通分量内的所有修改和查询操作都在根上进行即可。

需要维护区间修改和查询，显然可以用 **线段树**。
- 对于标记操作，将线段树内 $[l,r]$ 加 $1$。
- 对于撤销操作，将相应区间减 $1$ 即可。
- 对于查询操作，查询区间内最小值，最小值为 $0$ 说明有没有被标记的点，大于 $0$ 说明所有点均被标记。

最后是对空间的优化。修改操作（操作 $1$）至多有 $Q$ 次，那么最多找到 $Q$ 个不同的根。显然不能为每个根开树。此时（我）有两种思路：

1. 动态开点，给每一个访问到的根开一棵树,那么最多 $Q$ 棵树，查找某个根对应的树单次时间复杂度 $O(\log Q)$，总时间 $O(kQ + Q\log Q)$，空间 $O(Q \log m)$。
2. 离线处理，比较巧妙。对于 $Q$ 个操作按照要操作的根分类。每次只处理关于某一个根的操作，这样只需要一个树。**注意用完不能 memset 清空**，这样复杂度是 $O(mQ)$ 的。正确做法可以将之前对根的操作反过来执行（之前加1现在就减1，反之亦然）。时间 $O(k Q + Q \log m)$，空间 $O(m)$。

我实现时选择的是优化二（方便实现）。贴出代码，码风较差，见谅。

```cpp
#include<iostream>
#include<algorithm>
#include<string.h>
const int M=500001,K=201,Q=100001;
namespace TREE{
	const int Inf=0x3f3f3f3f;
	class SegmentTree{
		struct Node{int Val,Tag,L,R;}T[M<<2];
		inline int L(int u){return u<<1;}
		inline int R(int u){return (u<<1)+1;}
		inline int F(int u){return u>>1;}
		inline int Min(int A,int B){return A<B?A:B;}
		bool InRange(int L,int R,int u){
			return L<=T[u].L&&T[u].R<=R;
		}
		bool OutOfRange(int L,int R,int u){
			return T[u].R<L||R<T[u].L;
		}
		void MakeTag(int u,int Val){
			T[u].Val+=Val,T[u].Tag+=Val;
		}
		void PushUp(int u){
			T[u].Val=Min(T[L(u)].Val,T[R(u)].Val);
		}
		void PushDown(int u){
			if(T[u].Tag)MakeTag(L(u),T[u].Tag),MakeTag(R(u),T[u].Tag),T[u].Tag=0; 
		}
		void Build(int u,int l,int r){
			int Mid=(l+r)>>1;T[u]={0,0,l,r};
			if(l!=r)Build(L(u),l,Mid),Build(R(u),Mid+1,r),PushUp(u);
		}
		void Upd(int u,int l,int r,int Val){
			if(OutOfRange(l,r,u))	return ;
			if(InRange(l,r,u))	MakeTag(u,Val);
			else	PushDown(u),Upd(L(u),l,r,Val),Upd(R(u),l,r,Val),PushUp(u);
		}
		int Qry(int u,int l,int r){
			if(OutOfRange(l,r,u))	return Inf;
			if(InRange(l,r,u))	return T[u].Val;
			PushDown(u);return Min(Qry(L(u),l,r),Qry(R(u),l,r));
		}
	public:
		void Init(int n){Build(1,1,n);}
		void Update(int l,int r,int Val){Upd(1,l,r,Val);}
		int Query(int l,int r){return Qry(1,l,r);}
	};
};
using namespace std;
using namespace TREE;
struct Range{int L,R,D;}Rng[K];
struct Operate{int id,Opt,Idx,Val,L,R,*Ans;}Opt[Q];//Ans指向对应答案，排序时会打乱顺序
SegmentTree ST;int Ans[Q];
void Find(int &Idx,int k){//找根
	for(int i=k;i>=1;i--){
		if(Idx>Rng[i].R)	break;//不会再被剩下的区间更新
		if(Rng[i].L<=Idx&&Idx<=Rng[i].R)Idx-=((Idx-Rng[i].L+Rng[i].D)/Rng[i].D)*Rng[i].D;
	}
}
void Solve(int i,bool Erase){//Erase=1时反过来做清除
	switch(Opt[i].Opt){
		case 1:case 2:ST.Update(Opt[i].L,Opt[i].R,(Erase?-1:1)*Opt[i].Val);break;
		case 3:if(!Erase)*Opt[i].Ans=ST.Query(Opt[i].L,Opt[i].R);break;
	}
}
int main(){
	int n,m,k,q;cin>>n>>m>>k>>q;ST.Init(m);
	memset(Ans,-1,sizeof(Ans));
	for(int i=1,L1,L2,R1,R2;i<=k;i++)
		cin>>L1>>R1>>L2>>R2,Rng[i]={L2,R2,L2-L1};
	sort(Rng+1,Rng+1+k,[](Range A,Range B){return A.L<B.L;});
	for(int i=1,j;i<=q;i++){
		cin>>Opt[i].Opt;
		Opt[i].Ans=&Ans[i],Opt[i].id=i;
		switch(Opt[i].Opt){
			case 1:
				cin>>Opt[i].Idx>>Opt[i].L>>Opt[i].R;
				Opt[i].Val=1;Find(Opt[i].Idx,k);break;
			case 2:
				cin>>j;
				Opt[i]=Opt[j];Opt[i].Val=-1;Opt[i].id=i;
				Find(Opt[i].Idx,k);break;
			case 3:
				cin>>Opt[i].Idx>>Opt[i].L>>Opt[i].R;
				Find(Opt[i].Idx,k);break;
		}
	}
	sort(Opt+1,Opt+1+q,
    [](Operate A,Operate B){return A.Idx==B.Idx?A.id<B.id:A.Idx<B.Idx;});
	for(int i=1,Start=1;i<=q;i++){
		if(Opt[i].Idx!=Opt[i-1].Idx){//上一个根处理完了，现在换下一个
			for(int j=Start;j<i;j++)Solve(j,true);//清除
			Start=i;
		}
		Solve(i,false);
	}
	for(int i=1;i<=q;i++)if(Ans[i]!=-1)cout<<(Ans[i]?"Yes":"No")<<endl;//查询操作就输出答案
	return 0;
}
```
