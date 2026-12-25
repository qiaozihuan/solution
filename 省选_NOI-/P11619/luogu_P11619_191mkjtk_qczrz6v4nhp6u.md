### Solution

显然一个时刻合法的充要是满足 $l_1<l_2\le r_1<r_2$ 的区间对 $([l_1,r_1],[l_2,r_2])$ 为 $0$。对时间轴差分一下，将加入看作加入一个权值为 $1$ 的区间，删除看作加入一个权值为 $-1$ 的区间，那么就只剩加入操作了。

设一个区间 $[l,r]$ 的权值为 $v$，加入的时刻为 $t$，那么一个满足条件的区间对 $([l_1,r_1],[l_2,r_2])$ 会对答案的差分数组的 $\max(t_1,t_2)$ 处产生 $v_1\times v_2$ 的贡献。分讨一下 $t_1,t_2$ 的大小，剩下的就是个三维数点，cdq 即可。

### Code

```cpp
bool Mst;
#include<bits/stdc++.h>
using namespace std;
using ui=unsigned int;
using ll=long long;
using ull=unsigned long long;
using i128=__int128;
using u128=__uint128_t;
using pii=pair<int,int>;
#define fi first
#define se second
constexpr int N=2e5+5,mod=998244353;
int n,q;
struct node{
	int l,r,v,t;
	node(){l=r=v=t=0;}
	node(int _l,int _r,int _v,int _t){l=_l,r=_r,v=_v,t=_t;}
	bool operator <(const node &_)const{return t<_.t;}
};
node a[N],tmp[N];
ll ans[N];
int c[N];
inline void upd(int x,int v){
	for(;x<=n;x+=x&-x)c[x]+=v;
}
inline int ask(int x){
	int res=0;
	for(;x;x-=x&-x)res+=c[x];
	return res;
}
inline void clear(int x){
	for(;x<=n;x+=x&-x)
		if(c[x])c[x]=0;
		else break;
}
void solve(int l,int r){
	if(l==r)return;
	int mid=(l+r)>>1;
	solve(l,mid),solve(mid+1,r);
	int i=l,j=mid+1,k=l;
	while(i<=mid){
		while(j<=r&&a[i].l>=a[j].l)
			ans[a[j].t]+=a[j].v*(ask(a[j].r-1)-ask(a[j].l-1)),tmp[k++]=a[j++];
		upd(a[i].r,a[i].v),tmp[k++]=a[i++];
	}
	while(j<=r)
		ans[a[j].t]+=a[j].v*(ask(a[j].r-1)-ask(a[j].l-1)),tmp[k++]=a[j++];
	for(i=l;i<=mid;i++)clear(a[i].r);
	for(k=l;k<=r;k++)a[k]=tmp[k];
}
void work(){
	sort(a+1,a+q+1);
	solve(1,q);
	for(int i=1;i<=q;i++)
		a[i].l=n-a[i].l+1,a[i].r=n-a[i].r+1,swap(a[i].l,a[i].r);
}
bool Med;
int main(){
	cerr<<abs(&Mst-&Med)/1048576.0<<endl;
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin>>n>>q;
	for(int i=1;i<=q;i++){
		int op;cin>>op;
		if(op==1){
			int l,r;cin>>l>>r;
			a[i]=node(l,r,1,i);
		}
		else{
			int x;cin>>x;
			a[i]=node(a[x].l,a[x].r,-1,i);
		}
	}
	work();
	work();
	for(int i=1;i<=q;i++)
		cout<<((ans[i]+=ans[i-1])?"No":"Yes")<<'\n';
	return 0;
}
```
