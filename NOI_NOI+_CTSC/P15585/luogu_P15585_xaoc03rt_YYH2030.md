有点板。
--
>题意：给定两个序列 $a,b$，定义一个序列的一个区间合法当且仅当满足能通过若干次操作使这个区间内的每一个 $a$，变为对应的 $b$，每次操作为若有两个相同的数则可使其中一个加一，多次询问，每次询问一个区间合不合法。

看到这个定义，我们肯定要~~大胆猜测~~挖掘这个定义的性质。

容易发现区间合法等价于对于每个 $j$，都有若 $x\in[A_j,B_j)$ 则 $x\in\{B_x|x\in[l,r]\}$，也就是 $\bigcup_{i=L_j}^{R_j} [A_i,B_i) = \{B_i|i\in[l,r]\}$。

这个东西显然可以扩展成：$\bigcup_{i=L_j}^{R_j} [A_i,B_i] = \{B_i|i\in[l,r]\}$。

维护一下这个东西。

由于前者显然是包含后者的，所以两者相等等价于两集合大小相等。

先维护前者大小，明显是集合线段并，直接 ODT 加上 BIT 维护即可，后者也可以看作维护长度为 1 的线段，同前者。

:::info[code]

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define endl '\n'
int n,q;
ll tree[250005];
int lowbit(int x){
	return x&(-x);
}
void add(int x,ll d){
	for(int i=x;i<=n;i+=lowbit(i))
		tree[i]+=d;
}
ll query(int x){
	ll ans=0;
	while(x){
		ans+=tree[x];
		x-=lowbit(x);
	}
	return ans;
}
struct node{
	int l,r;
	mutable int v;
	node(int l,int r=-1,ll v=0):l(l),r(r),v(v){}
	node(){}
	bool operator <(const node &op)const{
		return l<op.l;
	}
};
vector<int>g[250005];
int t1[250005],t2[250005];
set<node>s;
set<node>::iterator split(int x){
	if(x>2e9)return s.end();
	set<node>::iterator id=--s.upper_bound((node){x,0,0});
	if(id->l==x)return id;
	int l=id->l,r=id->r,v=id->v;
	s.erase(id);
	s.insert(node(l,x-1,v));
	return s.insert(node(x,r,v)).first;
}
void modify(int l,int r,int x){
	set<node>::iterator idr=split(r+1),idl=split(l);
	for(auto it=idl;it!=idr;it++){
		if(!it->v)continue;
		add(it->v,-(it->r-it->l+1));
	}
	s.erase(idl,idr);
	s.insert(node(l,r,x));
	add(x,r-l+1);
}
vector<int>array_operation(vector<int>A,vector<int>B,vector<int>L,vector<int>R){
	n=A.size();
	q=L.size();
	vector<int>ans;
	for(int i=0;i<q;i++)g[R[i]].push_back(i);
	s.insert(node(1,(int)2e9,0));
	for(int i=0;i<n;i++){
		modify(A[i],B[i],i+1);
		for(int j:g[i])t1[j]=query(i+1)-query(L[j]);
	}
	s.clear();
	s.insert(node(1,2e9,0));
	for(int i=1;i<=n;i++)tree[i]=0;
	for(int i=0;i<n;i++){
		modify(B[i],B[i],i+1);
		for(int j:g[i])t2[j]=query(i+1)-query(L[j]);
	}
	for(int i=0;i<q;i++)ans.push_back((t1[i]==t2[i]));
	return ans;
}
```

:::
