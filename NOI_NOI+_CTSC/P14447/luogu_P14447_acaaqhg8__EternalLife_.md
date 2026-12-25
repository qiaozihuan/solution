我是天才威，我将制造无敌怪兽。
+ $a_{k}$：$\max a_i$，即攻击力最高的。
+ $c$：$b_i>a_{k}$ 的个数，即不可能打败的怪兽数。

则答案必为 $c+1$ 或 $c$，因为 $k$ 可能通过一些手段被打败。那么 $k$ 在什么情况下会被打败呢？
1. $c$ 个无敌怪兽中，存在 $a_x>b_k$。
2. $n-c-1$ 个不无敌怪兽中，有一个把 $k$ 反杀了，然后这个怪兽又被 $c$ 个无敌怪兽中的一个杀了。

第一种情况很好判，建棵以 $b$ 为权值的线段树维护即可，考虑如何判断第二种。

令把 $k$ 反杀的怪兽为 $j_1$，则有
$$
a_{j_1}>b_k,b_{j_1}<b_k
$$
为什么要有 $b_{j_1}<b_k$ 呢，因为没有哪个无敌怪兽能击杀 $k$（有就是第一种情况了），故只有 $b$ 变小，才有可能存在一个无敌怪兽将 $j_1$ 击杀。

那么 $j_1$ 又被谁击杀呢？令其为 $j_2$，则又有
$$
a_{j_2}>b_{j_1},b_{j_2}<b_{j_1}
$$
然后又有 $j_3$ 击杀 $j_2$，$j_4$ 击杀 $j_3\ldots$

总结一下，即存在一个序列 $j$，使得
$$
a_{j_{i+1}}>b_{j_{i}},b_{j_{i+1}}<b_{j_i}
$$
令活到最后的是 $j_N$，如果存在一个无敌怪兽使得 $a_x>b_{j_N}$，那么答案就是 $c$。

然后你发现这依然可以建以 $b$ 为权值的线段树维护，具体的，每个节点维护三个信息：
+ $cnt$：该区间内生物总数。
+ $mx$：该区间内所有生物的最大攻击力。
+ $mn$：从该区间的最大攻击力出发，通过接力能得到的最小防御力。

容易知道 $mn<mx$，然后考虑 pushup，具体的，分三种情况
1. $mx_l\geq mx_r$

则此时最大攻击力在左区间，而又因为左区间的 $b$ 整体小于右区间的 $b$（因为是按 $b$ 的权值建的线段树），故肯定不关右区间什么事了，全部继承左区间的即可。

2. $mx_l<mn_r$

则此时左区间的 $j$ 序列接不上右区间了，而最大值又在右区间，故肯定不关左区间什么事了，全部继承右区间即可。

3. $mx_l<mx_r,mx_l\geq mn_r$

则此时左右区间的 $j$ 序列可以接上，故 $mn$ 继承左区间的，$mx$ 继承右区间的。

$cnt$ 正常左右区间相加即可。

可以开一个 multiset 记录防御力同为 $b_l$ 的 $a$ 的最大值，而且也方便修改时的插入和删除。查询就按上面两种情况判断即可。记得离散化一下 $b$。 
:::success[Code]
```
#include<bits/stdc++.h>
#define endl '\n'
using namespace std;
const int maxn=8e5+10;
int n,q;
struct node{
	int l,r;
	int cnt,mx,mn;
}tr[4*maxn];
int v[maxn],a[maxn],b[maxn];
int x[maxn],y[maxn];
vector<int> vt;
int find(int x){
	return lower_bound(vt.begin(),vt.end(),x)-vt.begin()+1;
}
multiset<int> st[maxn];
void pushup(int id){
	if(tr[id<<1].mx>=tr[id<<1|1].mx){
		tr[id].mx=tr[id<<1].mx,tr[id].mn=tr[id<<1].mn;
	}
	else if(tr[id<<1].mx<tr[id<<1|1].mn){
		tr[id].mx=tr[id<<1|1].mx,tr[id].mn=tr[id<<1|1].mn;
	}
	else{
		tr[id].mx=tr[id<<1|1].mx,tr[id].mn=tr[id<<1].mn;
	}
	tr[id].cnt=tr[id<<1].cnt+tr[id<<1|1].cnt;
}
void build(int id,int l,int r){
	tr[id].l=l; tr[id].r=r;
	if(l==r){
		tr[id].cnt=st[l].size();
		tr[id].mn=1e9;
		if(st[l].size()) tr[id].mx=*st[l].rbegin(),tr[id].mn=vt[l-1];
		return;
	}
	int mid=(l+r)>>1;
	build(id<<1,l,mid); build(id<<1|1,mid+1,r);
	pushup(id);
}
void ins(int id,int x,int k){
	if(tr[id].l==tr[id].r){
		int l=tr[id].l;
		st[l].insert(k);
		tr[id].cnt=st[l].size();
		tr[id].mx=*st[l].rbegin();
		tr[id].mn=vt[l-1];
		return;
	}
	int mid=(tr[id].l+tr[id].r)>>1;
	if(x<=mid) ins(id<<1,x,k);
	else ins(id<<1|1,x,k);
	pushup(id);
}
void del(int id,int x,int k){
	if(tr[id].l==tr[id].r){
		int l=tr[id].l;
		st[l].erase(st[l].find(k));
		tr[id].cnt=st[l].size();
		tr[id].mn=1e9;
		if(st[l].size()) tr[id].mx=*st[l].rbegin(),tr[id].mn=vt[l-1];
		else tr[id].mx=0;
		return;
	}
	int mid=(tr[id].l+tr[id].r)>>1;
	if(x<=mid) del(id<<1,x,k);
	else del(id<<1|1,x,k);
	pushup(id); 
}
int query_cnt(int id,int l,int r){
	if(l<=tr[id].l&&tr[id].r<=r) return tr[id].cnt;
	int mid=(tr[id].l+tr[id].r)>>1,sum=0;
	if(l<=mid) sum+=query_cnt(id<<1,l,r);
	if(mid<r) sum+=query_cnt(id<<1|1,l,r);
	return sum;
}
int query_mx(int id,int l,int r){
	if(l<=tr[id].l&&tr[id].r<=r) return tr[id].mx;
	int mid=(tr[id].l+tr[id].r)>>1,maxx=0;
	if(l<=mid) maxx=max(maxx,query_mx(id<<1,l,r));
	if(mid<r) maxx=max(maxx,query_mx(id<<1|1,l,r));
	return maxx;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>n>>q;
	for(int i=1;i<=n;i++) cin>>a[i]>>b[i],vt.push_back(b[i]);
	for(int i=1;i<=q;i++) cin>>v[i]>>x[i]>>y[i],vt.push_back(y[i]);
	sort(vt.begin(),vt.end());
	vt.erase(unique(vt.begin(),vt.end()),vt.end());
	for(int i=1;i<=n;i++) st[find(b[i])].insert(a[i]);
	build(1,1,vt.size());
	int A=tr[1].mx,c=0,mn=tr[1].mn,mx=0;
	if(find(A+1)<=vt.size()) c=query_cnt(1,find(A+1),vt.size()),mx=query_mx(1,find(A+1),vt.size());
	if(mn>A||mx>=mn) cout<<c<<endl;
	else cout<<c+1<<endl;
	for(int i=1;i<=q;i++){
		del(1,find(b[v[i]]),a[v[i]]);
		a[v[i]]=x[i]; b[v[i]]=y[i];
		ins(1,find(b[v[i]]),a[v[i]]);
		A=tr[1].mx,c=0,mn=tr[1].mn,mx=0;
		if(find(A+1)<=vt.size()) c=query_cnt(1,find(A+1),vt.size()),mx=query_mx(1,find(A+1),vt.size());
		if(mn>A||mx>=mn) cout<<c<<endl;
		else cout<<c+1<<endl;
	}
 	return 0;
}
```
:::
~~怪兽王朝了有感觉吗。~~
