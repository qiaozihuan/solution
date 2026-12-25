# [P17826](https://www.luogu.com.cn/problem/P17826)

首先抛开修改，分析询问。

询问要求我们求出区间积水以及区间不被淹没柱子个数，可以发现所有不被淹没的柱子一定是某个前后缀最大值。区间积水也取决于前后缀最大值，记 $f_i$ 为位置 i 到开头的前缀最大值，$g_i$ 为位置 i 到结尾的后缀最大值， 则区间积水为 $\sum {( \min (f_i,g_i)-a_i)}$。考虑将 min 拆开，式子变为 $\sum {(f_i+g_i- \max (f_i,g_i)-a_i)}$ 此时 $\max (f_i,g_i)$ 为区间最大值，那么我们只需要知道 $\sum {f_i}$ 和 $\sum {g_i}$ 就可以回答询问。

考虑楼房重建线段树，可以在 $O(\log^2 n)$ 时间内求出前缀最大值个数。前缀最大值和以及后缀最大值个数，后缀最大值和可以仿照前缀最大值个数一并求出，修改直接打懒标记即可，注意标记下放顺序。

有什么不懂的可以看代码。\
总时间复杂度为 $O(q\log^2 n)$。

Code：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define il inline
#define ll long long
#define int long long
#define N 200010
int n,m;
int a[N];
struct node{
	int l,r,prec,sufc,num;
	ll sum,mx,pres,sufs,taga,tagx;
}w[N*4];
void make_taga(int u,int x){
	w[u].mx+=x;
	w[u].pres+=1ll*(w[u].r-w[u].l+1)*x;
	w[u].sufs+=1ll*(w[u].r-w[u].l+1)*x;
	w[u].sum+=1ll*(w[u].r-w[u].l+1)*x;
	w[u].taga+=x;
}
void make_tagx(int u,int x){
	w[u].mx=x;
	w[u].prec=w[u].sufc=w[u].num=w[u].r-w[u].l+1;
	w[u].pres=w[u].sufs=w[u].sum=1ll*(w[u].r-w[u].l+1)*x;
	w[u].tagx=x;
	w[u].taga=0;
}
void down(int u){
    if(w[u].l==w[u].r) return ;
	if(w[u].tagx!=-1){
		make_tagx(u<<1,w[u].tagx);
		make_tagx(u<<1|1,w[u].tagx);
		w[u].tagx=-1;
	}
	if(w[u].taga){
		make_taga(u<<1,w[u].taga);
		make_taga(u<<1|1,w[u].taga);
		w[u].taga=0;
	}
}
int clacpre(int u,int t){
	down(u);
	if(w[u].mx<t) return 0;
	if(w[u].mx==t) return w[u].num;
	if(w[u].r==w[u].l) return 1;
	if(w[u<<1].mx<t) return clacpre(u<<1|1,t);
	else if(w[u<<1].mx==t) return w[u<<1].num+w[u].prec-w[u<<1].prec;
	else return clacpre(u<<1,t)+w[u].prec-w[u<<1].prec;
}
int clacsuf(int u,int t){
	down(u);
	if(w[u].mx<t) return 0;
	if(w[u].mx==t) return w[u].num;
	if(w[u].r==w[u].l) return 1;
	if(w[u<<1|1].mx<t) return clacsuf(u<<1,t);
	else if(w[u<<1|1].mx==t) return w[u<<1|1].num+w[u].sufc-w[u<<1|1].sufc;
	else return clacsuf(u<<1|1,t)+w[u].sufc-w[u<<1|1].sufc;
}
ll clacpresum(int u,int t){
	down(u);
	if(w[u].mx<=t) return (w[u].r-w[u].l+1)*t;
	if(w[u].r==w[u].l){
		return w[u].mx;
	}	
	if(w[u<<1].mx<t){
		return 1ll*(w[u<<1].r-w[u<<1].l+1)*t+clacpresum(u<<1|1,t);
	}else if(w[u<<1].mx>t) return clacpresum(u<<1,t)+w[u].pres-w[u<<1].pres;
	else return 1ll*(w[u<<1].r-w[u<<1].l+1)*t+w[u].pres-w[u<<1].pres;
}
ll clacsufsum(int u,int t){
	down(u);
	if(w[u].mx<=t) return (w[u].r-w[u].l+1)*t;
	if(w[u].r==w[u].l){
		return w[u].mx;
	}	
	if(w[u<<1|1].mx<t){
		return 1ll*(w[u<<1|1].r-w[u<<1|1].l+1)*t+clacsufsum(u<<1,t);
	}else if(w[u<<1|1].mx>t) return clacsufsum(u<<1|1,t)+w[u].sufs-w[u<<1|1].sufs;
	else return 1ll*(w[u<<1|1].r-w[u<<1|1].l+1)*t+w[u].sufs-w[u<<1|1].sufs;
}
void push(int u){
	if(w[u<<1].mx<w[u<<1|1].mx) w[u].mx=w[u<<1|1].mx,w[u].num=w[u<<1|1].num;
	else if(w[u<<1].mx>w[u<<1|1].mx) w[u].mx=w[u<<1].mx,w[u].num=w[u<<1].num;
	else w[u].mx=w[u<<1].mx,w[u].num=w[u<<1].num+w[u<<1|1].num;
	w[u].sum=w[u<<1].sum+w[u<<1|1].sum;
	w[u].prec=w[u<<1].prec+clacpre(u<<1|1,w[u<<1].mx);
	w[u].sufc=w[u<<1|1].sufc+clacsuf(u<<1,w[u<<1|1].mx);
	w[u].pres=w[u<<1].pres+clacpresum(u<<1|1,w[u<<1].mx);
	w[u].sufs=w[u<<1|1].sufs+clacsufsum(u<<1,w[u<<1|1].mx);
}
void bld(int u,int l,int r){
	w[u].l=l,w[u].r=r;
	w[u].tagx=-1;
	if(l==r){
		w[u].mx=w[u].pres=w[u].sufs=w[u].sum=a[l];
		w[u].prec=w[u].sufc=1;
		w[u].num=1;
		return ;
	}
	int mid=l+r>>1;
	bld(u<<1,l,mid);
	bld(u<<1|1,mid+1,r);
	push(u);
}
void modf(int u,int l,int r,int k,int v){
	if(l==r){
		w[u].mx=w[u].pres=w[u].sufs=w[u].sum=v;
        w[u].taga=0,w[u].tagx=-1;
		return ;
	}
	down(u);
	int mid=l+r>>1;
	if(k<=mid) modf(u<<1,l,mid,k,v);
	else modf(u<<1|1,mid+1,r,k,v);
	push(u);
}
void changea(int u,int l,int r,int L,int R,int v){
	if(L<=l&&r<=R){
		make_taga(u,v);
		return ;
	}
	down(u);
	int mid=l+r>>1;
	if(L<=mid) changea(u<<1,l,mid,L,R,v);
	if(mid<R) changea(u<<1|1,mid+1,r,L,R,v);
	push(u);
}
void changex(int u,int l,int r,int L,int R,int v){
	if(L<=l&&r<=R){
		make_tagx(u,v);
		return ;
	}
	down(u);
	int mid=l+r>>1;
	if(L<=mid) changex(u<<1,l,mid,L,R,v);
	if(mid<R) changex(u<<1|1,mid+1,r,L,R,v);
	push(u);
}
vector<int> nd;
void getnd(int u,int l,int r,int L,int R){
	if(L<=l&&r<=R){
		nd.emplace_back(u);
		return ;
	}
    down(u);
	int mid=l+r>>1;
	if(L<=mid) getnd(u<<1,l,mid,L,R);
	if(mid<R) getnd(u<<1|1,mid+1,r,L,R);
}
ll query4(int ql,int qr){
	nd.clear();
	getnd(1,1,n,ql,qr);
	ll ans=0,mx=-1;
	for(int u:nd){
		ans+=clacpre(u,mx);
		mx=max(mx,w[u].mx);
	}
	mx=-1;
	for(int i=nd.size()-1;i>=0;i--){
		int u=nd[i];
		ans+=clacsuf(u,mx);
		mx=max(mx,w[u].mx);
	}
	ll mxcnt=0;
	mx=-1;
	for(int u:nd){
		if(w[u].mx>mx) mxcnt=w[u].num,mx=w[u].mx;
		else if(w[u].mx==mx) mxcnt+=w[u].num;
	}
	return ans-mxcnt;
}
ll query5(int ql,int qr){
	nd.clear();
	getnd(1,1,n,ql,qr);	
	ll ans=0,mx=-1,M=-1;
	for(int u:nd){
		ans+=clacpresum(u,mx);
        ans-=w[u].sum;
		mx=max(w[u].mx,mx);
	}
	M=mx;
	mx=-1;
	for(int i=nd.size()-1;i>=0;i--){
		int u=nd[i];
		ans+=clacsufsum(u,mx);
		mx=max(mx,w[u].mx);
	}
	return ans-M*(qr-ql+1);
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++) cin>>a[i];
	bld(1,1,n);
	while(m--){
		int op;
		cin>>op;
		if(op==1){
			int i,x;
			cin>>i>>x;
			modf(1,1,n,i,x);
		}else if(op==2){
			int l,r,x;
			cin>>l>>r>>x;
			changex(1,1,n,l,r,x);
		}else if(op==3){
			int l,r,x;
			cin>>l>>r>>x;
			changea(1,1,n,l,r,x);
		}else if(op==4){
			int l,r;
			cin>>l>>r;
			cout<<query4(l,r)<<'\n';
		}else{
			int l,r;
			cin>>l>>r;
			cout<<query5(l,r)<<'\n';
		}
	}

}


```
