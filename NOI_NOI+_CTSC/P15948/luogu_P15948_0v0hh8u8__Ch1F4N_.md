考虑对于单组询问怎么做。

首先可以取 $t_i$ 的一个前缀 $[1,r]$，我们只能接这里面的任务，然后不难发现每次贪心地取最后一个任务是对的，并且如果取到不能取了就一定结束了，故我们可以取其一个极长的后缀 $[l,r]$ 满足对于任意 $i \in [l,r]$ 都有 $t_i+L \geq B+(i-l+1) \times L$。

考虑线段树上二分，我们对于一个线段树上的区间 $[lt,rt]$ 而言，如果可以让 $l$ 取到 $\leq lt$ 的位置就计算 $[lt,rt]$ 对答案的约束并递归 $<lt$ 的区间，否则就在这个区间内递归。

这个过程中我们需要对线段树上的一个区间做一个行如 $\min(y-k \times x)$ 的最小值，考虑建出凸包之后将所有询问按照 $k$ 排序后移动指针即可，时间复杂度 $O((m+q) \log m)$，需要卡卡常。

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int maxn = 2e6+114;
pair<int,ll> stk[23][maxn];
int tp[maxn<<2];
ll T[maxn],L;
const int maxq = 4e5+114;
bool chk(pair<int,ll> P1,pair<int,ll> P2,pair<int,ll> P3){
	//k(P2,P1)>K(P3,P2)
	return (P2.second-P1.second)*(P3.first-P2.first)>=(P3.second-P2.second)*(P2.first-P1.first);
}
void pushup(int cur,int h,int lt,int rt){
	tp[cur]=tp[cur<<1];
	for(int i=1;i<=tp[cur<<1];i++) stk[h][lt+i-1]=stk[h+1][lt+i-1];
	int mid=(lt+rt)>>1;
	for(int i=1;i<=tp[cur<<1|1];i++){
		pair<int,ll> now=stk[h+1][mid+i];
		while(tp[cur]>=2&&chk(stk[h][lt+tp[cur]-2],stk[h][lt+tp[cur]-1],now)==true) tp[cur]--;
		++tp[cur];
		stk[h][lt+tp[cur]-1]=now;
	}
}
void build(int cur,int lt,int rt,int h=0){
	if(lt==rt){
		tp[cur]++;
		stk[h][lt]=make_pair(lt,T[lt]+L);
		return ;
	}	
	int mid=(lt+rt)>>1;
	build(cur<<1,lt,mid,h+1);
	build(cur<<1|1,mid+1,rt,h+1);
	pushup(cur,h,lt,rt);
}
ll ask(int cur,int lt,int rt,int h,ll c){
	while(tp[cur]>=2&&stk[h][lt-1+tp[cur]-1].second-stk[h][lt-1+tp[cur]-1].first*c<=stk[h][lt-1+tp[cur]].second-stk[h][lt-1+tp[cur]].first*c) tp[cur]--;
	return stk[h][lt-1+tp[cur]].second-stk[h][lt-1+tp[cur]].first*c;
}//min(y-x*c)
//y-x*c>=k
//max(k) 满足 y>=x*c+k 对所有 (x,y) 成立
//询问给出 R,c1,c2
//找到最大的 L 满足对于所有 i \in [L,R] 均满足
//b[i]>=c2+(i-L+1)*c1
//b[i]-i*c1>=c2-L*c1+c1
//L*c1>=c2+c1-min(b[i]-i*c1)
//L>=(c2+c1-min(b[i]-i*c1))/c1
//首先 c2+=c1
int query(int cur,int lt,int rt,int R,ll c1,ll c2,ll &lim,int h=0){
	if(lt==rt){
		if(lt>=lim&&ask(cur,lt,rt,h,c1)>=c2-lt*c1){
			ll c3=ask(cur,lt,rt,h,c1);
			lim=max(lim,(c2-c3+c1-1)/c1);		
			return lt;
		}
		else return lt+1;
	}
	int mid=(lt+rt)>>1;
	if(R<=mid) return query(cur<<1,lt,mid,R,c1,c2,lim,h+1);
	else{
		if(R>=rt){
			//特判全部合法的情况
			if(lt>=lim&&ask(cur,lt,rt,h,c1)>=c2-lt*c1){
				ll c3=ask(cur,lt,rt,h,c1);
				lim=max(lim,(c2-c3+c1-1)/c1);	
				return lt;
			}else{
				int res=query(cur<<1|1,mid+1,rt,R,c1,c2,lim,h+1);
				if(res>mid+1) return res;
				else{
					return query(cur<<1,lt,mid,R,c1,c2,lim,h+1);
				}
			}
		}else{
			int res=query(cur<<1|1,mid+1,rt,R,c1,c2,lim,h+1);
			if(res>mid+1) return res;
			else{
				return query(cur<<1,lt,mid,R,c1,c2,lim,h+1);
			}
		}
	}
}
pair< pair<ll,ll>,int> Q[maxq];
int ans[maxq];
ll n;
int m,q;
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m>>L>>q;
	for(int i=1;i<=m;i++) cin>>T[i];
	for(int i=1;i<=q;i++){
		ll a,b;
		cin>>a>>b;
		Q[i]={{a,b},i};
	}
	sort(Q+1,Q+q+1);
	reverse(Q+1,Q+q+1);
	build(1,1,m);
	for(int i=1;i<=q;i++){
		ll c1=Q[i].first.first;
		if(T[1]<=Q[i].first.second){
			int lt=1,rt=m+1;
			while(lt+1<rt){
				int mid=(lt+rt)>>1;
				if(T[mid]<=Q[i].first.second) lt=mid;
				else rt=mid;
			}
			int R=lt;
			ll c2=Q[i].first.second;
			ll lim=0;
			c2+=c1;
			ans[Q[i].second]=R-query(1,1,m,R,c1,c2,lim)+1;
		}	
	}
	for(int i=1;i<=q;i++) cout<<ans[i]<<"\n";
	return 0;
}	
/*
100 10 81 1
2 21 23 48 54 70 72 72 73 74 
6 87
*/

```
