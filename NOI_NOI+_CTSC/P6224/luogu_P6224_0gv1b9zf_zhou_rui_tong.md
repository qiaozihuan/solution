## 题目大意
动态插入点，求某坐标到所有点距离的最值。

## 思路
KD 树维护点集，递归找答案，若当前子树不可能更新答案，即可剪枝，每遍历到一点再与当前答案取最优值即可。

## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll oo=2e9;
int n,rt,tot,rb[200005],N,g;
ll x,y,S,op;
bool d;
struct qq{
	int l,r,sz;
	ll lx,rx,ly,ry,x,y;
}s[200005];
bool cmp(int a,int b){
	if(d){
		if(s[a].x!=s[b].x)return s[a].x<s[b].x;
		else return s[a].y<s[b].y;
	}
	else{
		if(s[a].y!=s[b].y)return s[a].y<s[b].y;
		else return s[a].x<s[b].x;
	}
}
void push_up(int x){
	s[x].lx=min({s[s[x].l].lx,s[s[x].r].lx,s[x].x});
	s[x].rx=max({s[s[x].l].rx,s[s[x].r].rx,s[x].x});
	s[x].ly=min({s[s[x].l].ly,s[s[x].r].ly,s[x].y});
	s[x].ry=max({s[s[x].l].ry,s[s[x].r].ry,s[x].y});
	s[x].sz=s[s[x].l].sz+s[s[x].r].sz+1;
	return ;
}
void clt(int x){
	if(x==0)return ;
	N++;
	rb[N]=x;
	clt(s[x].l);
	clt(s[x].r);
	return ;
}
void rebuild(int &x,int l,int r,int dep){
	if(l>r){
		x=0;
		return ;
	}
	int m=(l+r)>>1;
	d=dep&1;
	nth_element(rb+l,rb+m,rb+r+1,cmp);
	x=rb[m];
	rebuild(s[x].l,l,m-1,dep+1);
	rebuild(s[x].r,m+1,r,dep+1);
	push_up(x);
	return ;
}
void add(int &x,int u,int dep){
	if(x==0){
		x=u;
		return ;
	}
	d=dep&1;
	if(d){
		if(s[u].x<s[x].x)add(s[x].l,u,dep+1);
		else add(s[x].r,u,dep+1);
	}
	else{
		if(s[u].y<s[x].y)add(s[x].l,u,dep+1);
		else add(s[x].r,u,dep+1);
	}
	push_up(x);
	if(max(s[s[x].l].sz,s[s[x].r].sz)*4>s[x].sz*3){
		N=0;
		clt(x);
		rebuild(x,1,N,dep);
	}
	return ;
}
void ans(int x,ll u,ll v,bool p){
	if(x==0)return ;
	if(p&&max({s[x].lx-u,0ll,u-s[x].rx})+max({s[x].ly-v,0ll,v-s[x].ry})>=S)return ;//无法更新答案，提前剪枝
	if(!p&&max(abs(s[x].lx-u),abs(u-s[x].rx))+max(abs(s[x].ly-v),abs(v-s[x].ry))<=S)return ;//剪枝
	if(p)S=min(S,abs(u-s[x].x)+abs(v-s[x].y));
	else S=max(S,abs(u-s[x].x)+abs(v-s[x].y));
	ans(s[x].l,u,v,p);
	ans(s[x].r,u,v,p);
	return ;
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cin>>n;
	s[0]={0,0,0,oo,-oo,oo,-oo,0,0};
	for(int i=1;i<=n;i++){
		cin>>x>>y;
		tot++;
		s[tot]={0,0,1,x,x,y,y,x,y};
		N++;
		rb[i]=tot;
	}
	rebuild(rt,1,N,1);//直接重建，减少时间开销
	cin>>g;
	while(g--){
		cin>>op>>x>>y;
		if(op==0){
			tot++;
			s[tot]={0,0,1,x,x,y,y,x,y};
			add(rt,tot,1);
		}
		if(op==1){
			S=oo*2;
			ans(rt,x,y,1);
			cout<<S<<"\n";
		}
		if(op==2){
			S=-1;
			ans(rt,x,y,0);
			cout<<S<<"\n";
		}
	}
	return 0;
}
```
