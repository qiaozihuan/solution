# 题解：[P9910 [COCI 2023/2024 #2] Dizalo](https://www.luogu.com.cn/problem/P9910)
题意不再赘述，直接讲解做法。

首先显然，最终答案一定是 $n+rest$ 其中 $rest$ 是出了正常下电梯以外的多余下电梯次数。并且每次出电梯后的最优重排策略一定是按 $a_i$ 从小到大排列，因为这样的话重排后的人该下电梯时不会在对 $rest$ 做出贡献。由此可知，对于 $rest$ 做出贡献的人一定是序列中的后缀最大值，而它对于 $rest$ 的贡献是在他前面的 $a_j$ 的数量。也就是说我们只需要求出所有后缀最小值的贡献就好。这里，我们设后缀最大值的集合为 $S$ ， $S$ 对于全集的补集为 $A$ ，如果没有删除操作，这个答案很好计算，但是如果有删除操作的话，就需要在 $O(\log n)$ 的复杂度下动态维护这两个集合，注意到 $a_i$ 构成一个 $1 \sim n$ 的排列。因为我们需要的是对于每个 $i \in S$ 满足 $j<i$ 并且 $a_j > a_i$ 的 $j$ 的数量。所以可以考虑分别用两棵值域树状数组动态维护一个集合。一棵维护下标，一棵维护 $a_i$ 。那么，如何修改呢？对于 $S$ 中的元素 $i$ ，我们需要减去它的贡献，也就是 $A$ 中下标小于 $i$ 且 $a_j>a_i$ 的 $j$ 的数量，在这之后在树状数组中删掉它。对于在 $A$ 中的元素 $i$ 同理，只不过贡献变成了 $S$ 中 $j>i$ 且 $a_j<a_i$ 的 $j$ 的数量。

如果只有上面这些，你会发现你WA了,为什么呢？手玩第一个样例，你会发现在把 $1$ 删除后，第一位的 $3$ 变成了后缀最大值，也就是说，在若干次删除后，有些数可能会从 $A$ 进入到 $S$ 中。而它进入 $S$ 的时间显然是在它后面最后一个比它小的元素被删掉的时候。如何获得这个时候呢？我们可以把删除操作离线下来，对于一个元素 $i$ ，如果他在第 $t$ 次询问被删除，则设 $del_i=t$ ，如果这个元素始终没有被删除，那么设 $del_i=+\infty$ 。
再维护一棵求前缀最大值的值域树状数组来倒序插入 $del_i$ ，插入前查询前缀最大值就是这个数进入 $S$ 的时间。在每次询问删去一个元素后，把这一时刻需要加入 $S$ 的元素加上它在 $S$ 中的贡献后在 $A$ 中删去它，在 $S$ 中加入它即可。
下面是我的代码，不理解的或者实现细节可以看代码。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define lowbit(x) (-x&x)
int n,q;
constexpr int N=1e5+10;
int a[N];
struct BIT{
	int tr[N];
	void updateval(int x,int val){
		for(;x<=n;x+=lowbit(x)){
			tr[x]+=val;
		}
	}
	void updatemx(int x,int val){
		for(;x<=n;x+=lowbit(x)){
			tr[x]=max(tr[x],val);
		}
	}
	inline int queval(int x){
		int ret=0;
		for(;x;x-=lowbit(x)){
			ret+=tr[x];
		}
		return ret;
	}
	inline int quemx(int x){
		int ret=0;
		for(;x;x-=lowbit(x)){
			ret=max(ret,tr[x]);	
		}
		return ret;
	}
}qaval,qsval,qaid,qsid,ql;
int hmn[N],l[N],del[N];
int cnta=0,c=0;
int x[N];
bool vis[N];
vector<int> add[N];
signed main(){
	cin>>n>>q;
	int m=n;
	for(int i=1;i<=n;i++){
		cin>>a[i];
		hmn[i]=n;
		del[i]=q+1;
	}
	for(int i=1;i<=q;i++){
		cin>>x[i];
		del[x[i]]=i;
	}
	for(int i=n;i;i--){
		l[i]=ql.quemx(a[i]-1);
		ql.updatemx(a[i],del[i]);
	}
	hmn[n+1]=n;
	for(int i=n;i>0;i--){
		if(!l[i]){
			vis[i]=1;
			qsval.updateval(a[i],1);
			qsid.updateval(i,1);
			hmn[i]=a[i];
		}
		else{
			qaval.updateval(a[i],1);
			qaid.updateval(i,1);
			hmn[i]=hmn[i+1];
			cnta++;
		}
	}
	for(int i=1;i<=n;i++){
		if(a[i]==hmn[i]){
			int dlt=(cnta-qaval.queval(a[i]))-(cnta-qaid.queval(i));
			c+=dlt;
		}
	}
	cout<<n+c<<' ';
	for(int i=1;i<=n;i++){
		if(l[i]&&l[i]<=q&&l[i]<del[i]){
			add[l[i]].push_back(i);
		}
	}
	for(int i=1;i<=q;i++){
		if(vis[x[i]]){
			c-=(cnta-qaval.queval(a[x[i]]))-(cnta-qaid.queval(x[i]));
			qsval.updateval(a[x[i]],-1);
			qsid.updateval(x[i],-1);
		}
		else{
			c-=qsval.queval(a[x[i]]-1)-qsid.queval(x[i]-1);
			qaval.updateval(a[x[i]],-1);
			qaid.updateval(x[i],-1);
			cnta--;
		}
		for(int j:add[i]){
			c+=(cnta-qaval.queval(a[j]))-(cnta-qaid.queval(j));
			qaval.updateval(a[j],-1);
			qaid.updateval(j,-1);
			cnta--;
			qsval.updateval(a[j],1);
			qsid.updateval(j,1);
			vis[j]=1;
		}
		m--;
		cout<<m+c<<' ';
	}
	return 0;
}
```
