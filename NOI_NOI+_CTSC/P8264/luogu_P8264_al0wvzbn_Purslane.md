# Solution

考虑一个很唐的做法。

一个数经过这些数的任意次操作，都在范围 $[0,v]$ 中。所以你可以设 $f(x)$ 若干次操作后的结果，它的定义域和值域都是 $[0,v]$。那么只需要快速维护复合函数 $f(|x-v|)$ 的结果。如果用一颗可持久化平衡树维护，只需要做到区间翻转区间移动。~~我可持久化平衡树写挂了调了两个小时，因为少写了一个 `return`~~。本题中考虑分块，对于每个关键点，预处理出每个数执行了这个点到下个关键点中所有操作之后的结果即可。

第一部分复杂度 $O(n \log n)$，第二部分复杂度 $O(n \sqrt n)$——可以认为总体复杂度为 $O(n \sqrt n)$。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=100000+10,MAXM=50000000,MAXK=320+10;
int n,m,a[MAXN],len,L[MAXN],R[MAXN],bl[MAXN],nxt[MAXK][MAXN];
namespace DS {
	int rt,tot,roll;
	struct Node {int lson,rson,sze,v;bool flp;}t[MAXM];
	void push_up(int u) {return t[u].sze=t[t[u].lson].sze+t[t[u].rson].sze+1,void();}
	int copy(int u) {return t[++tot]=t[u],tot;}
	int get_node(int u) {return t[++tot]={0,0,1,u,0},tot;}
	void push_down(int u) {
		if(t[u].flp) {
			swap(t[u].lson,t[u].rson);
			if(t[u].lson) t[u].lson=copy(t[u].lson),t[t[u].lson].flp^=1;
			if(t[u].rson) t[u].rson=copy(t[u].rson),t[t[u].rson].flp^=1;
			t[u].flp=0;
		}
		return ;	
	}
	void split(int u,int v,int& p,int& q) {
		if(!u) return p=q=0,void();
		push_down(u),u=copy(u);
		if(t[t[u].lson].sze>=v) return q=u,split(t[u].lson,v,p,t[u].lson),push_up(u),void();
		return p=u,split(t[u].rson,v-t[t[u].lson].sze-1,t[u].rson,q),push_up(u),void();
	}
	int merge(int u,int v,int dep=0) {
		if(!u||!v) return u|v;
		push_down(u),push_down(v);
		if(1ll*rand()*(t[u].sze+t[v].sze)<=1ll*t[u].sze*(1ll*RAND_MAX)) return u=copy(u),t[u].rson=merge(t[u].rson,v,dep+1),push_up(u),u;
		return v=copy(v),t[v].lson=merge(u,t[v].lson,dep+1),push_up(v),v;
	}
	int build(int l,int r,int dep=0) {
		if(l>r) return 0;
		int mid=l+r>>1,u=get_node(mid);
		return t[u].lson=build(l,mid-1,dep+1),t[u].rson=build(mid+1,r,dep+1),push_up(u),u;
	}
	void check(int u,vector<int> &vc) {
		if(!u) return ;
		u=copy(u),push_down(u),check(t[u].lson,vc),vc.push_back(t[u].v),check(t[u].rson,vc);
		return ;	
	}
};
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	srand(time(NULL));
	cin>>n>>m,len=sqrt(n); ffor(i,1,n) cin>>a[i];
	DS::rt=DS::build(0,100000),DS::roll=DS::tot;
	ffor(i,1,len) L[i]=R[i-1]+1,R[i]=i*len;
	if(R[len]!=n) ++len,L[len]=R[len-1]+1,R[len]=n;
	ffor(i,1,len) ffor(j,L[i],R[i]) bl[j]=i; 
	ffor(i,1,len) {
		int tmp=DS::rt;
		roff(j,R[i],L[i]) {
			int v=a[j];
			int A,B,C;
			DS::split(tmp,100000-v+1,A,C);DS::split(tmp,v+1,B,C);DS::split(B,1,C,B);DS::t[B].flp^=1;tmp=DS::merge(B,A);
		}
		vector<int> vc;
		DS::check(tmp,vc);
		ffor(j,0,100000) nxt[i][j]=vc[j];
		DS::tot=DS::roll;
	}
	int lstans=0;
	ffor(i,1,m) {
		int l,r,v;
		cin>>l>>r>>v,l^=lstans,r^=lstans,v^=lstans;
		if(bl[l]==bl[r]) {
			ffor(j,l,r) v=abs(v-a[j]);
			cout<<(lstans=v)<<'\n';
			continue ;
		}
		ffor(j,l,R[bl[l]]) v=abs(v-a[j]);
		ffor(j,bl[l]+1,bl[r]-1) v=nxt[j][v];
		ffor(j,L[bl[r]],r) v=abs(v-a[j]);
		cout<<(lstans=v)<<'\n';
	}
	return 0;
}
```
