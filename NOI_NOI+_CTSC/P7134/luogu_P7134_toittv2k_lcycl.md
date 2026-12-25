区间推平和区间幂次和，珂朵莉树板子。  

和板子区别在于：区间推平是有限制的。我们可以把将要推平的区间存到数组里，再暴力判断推平，最后存回去。

注意：这里的区间推平有限制，导致可能出现这种情况：`a b a b a b……`。在这种请况下，快速幂将多次计算同一个数的幂次，效率很低。但只要在快速幂里加一个记忆化就可以了。

## 代码
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e5;
struct Node{
	int l,r;
	mutable int v;
	Node(const int &ld=0,const int &rd=0,const int &val=0) : l(ld),r(rd),v(val) {}
	bool operator < (const Node &o) const {return l<o.l;}
};
int mo[N+1],an[N+1];
int ksm(int n,int m,int mod){
	int ans=1;
	if(mo[n]==mod) return an[n];
	int b=n;
	while(m){
		if(m&1) ans*=n,ans%=mod;
		n*=n;
		n%=mod;
		m/=2;
	}
	mo[b]=mod;
	an[b]=ans;
	return ans%mod;
}
set<Node> odt;
set<Node>::iterator split(int pos){
	set<Node>::iterator it=odt.lower_bound(Node(pos,0,0));
	if(it!=odt.end()&&it->l==pos) return it;
	it--;
	int l=it->l,r=it->r,v=it->v;
	odt.erase(it);
	odt.insert(Node(l,pos-1,v));
	return odt.insert(Node(pos,r,v)).first;
}
//void assign(int l,int r,int v){
//	set<Node>::iterator itr=split(r+1),itl=split(l);
//	odt.erase(itl,itr);
//	odt.insert(Node(l,r,v));
//}
void assign(int l,int r,int u,int v,int w){
	Node cyc[N+1];
	set<Node>::iterator itr=split(r+1),itl=split(l);
	int top=0,last=0;
	for(set<Node>::iterator i=itl;i!=itr;i++){
		int val=i->v;
		cyc[++top]=*i;
		if(u<=val&&val<=v) cyc[top].v=w;
	}
	odt.erase(itl,itr);
	for(int i=1;i<=top;i++){
		if(i==1||cyc[i-1].v!=cyc[i].v){
			if(last) odt.insert(Node(last,cyc[i-1].r,cyc[i-1].v));
			last=cyc[i].l;
		}
	}
	odt.insert(Node(last,r,cyc[top].v));
}
int solve(int l,int r,int t,int k){
	int cnt=0;
	set<Node>::iterator itr=split(r+1),itl=split(l);
	for(set<Node>::iterator i=itl;i!=itr;i++){
		cnt+=ksm(i->v,t,k)*(i->r-i->l+1);
		cnt%=k;
	}
	return cnt;
}
signed main(){
	int n,m;
	cin>>n>>m;
	int a;
	int sum=0;
	for(int i=1;i<=n;i++) cin>>a,odt.insert(Node(i,i,a));
	for(int i=1;i<=m;i++){
		int op,l,r,u,v,w,t,k;
		cin>>op;
		if(op==0){
			cin>>l>>r>>u>>v>>w;
			assign(l,r,u,v,w);
		}
		else{
			cin>>l>>r>>t>>k;
			sum^=solve(l,r,t,k);
		}
	}
	cout<<sum;
	return 0;
}
```
