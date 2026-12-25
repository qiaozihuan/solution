题目写的什么玩意，通过简单的转化可以得到每条限制等价于 $a_{l-1}\oplus a_r=val$，要求 $a_0=0,0\leq a_i<2^k$，求方案数。

显然可以用带权并查集处理有用限制组数。

不难发现每个限制存在的时间是一段区间，考虑线段树分治，离线下来跑可撤销带权并查集即可。总复杂度 $O(n\log^2n)$。

具体细节见代码。

```cpp
#include<bits/stdc++.h>
#define int long long
#define mid ((l+r)>>1)
using namespace std;
const int mod=998244353;
int qp(int a,int b){
	if(b<0) b=mod-b-1;
	int ans=1;
	while(b){
		if(b&1) (ans*=a)%=mod;
		(a*=a)%=mod;
		b>>=1;
	}
	return ans;
}
int opt[1000005],lv[1000005],rv[1000005],vv[1000005],lst[1000005];
vector<pair<pair<int,int>,int>> vc[4000005];
int f[200005],tof[200005],siz[200005],n,q,k;
vector<pair<int,pair<int,pair<int,int>>>> rem[4000005];
int find(int i){
	return f[i]==i?f[i]:find(f[i]);
}
int qlen(int i){
	return f[i]==i?0:qlen(f[i])^tof[i];
}
void add(int i,int l,int r,int ql,int qr,pair<pair<int,int>,int> cg){
	if(ql<=l&&r<=qr){
		vc[i].push_back(cg);
		return ;
	}
	if(ql<=mid) add(i*2,l,mid,ql,qr,cg);
	if(qr>mid) add(i*2+1,mid+1,r,ql,qr,cg);
}
void del(int i){
	for(auto v:rem[i]){
		f[v.first]=v.second.first;
		siz[v.first]=v.second.second.first;
		tof[v.first]=v.second.second.second;
	}
}
void solve(int i,int l,int r,int num){
	for(auto v:vc[i]){
		if(num==-1) break;
		int x=v.first.first,y=v.first.second,w=v.second;
		int X=find(x),Y=find(y);
		w^=qlen(x)^qlen(y);
		if(X==Y){
			if(w!=0){
				num=-1;
				break;
			}
			continue;
		}
		if(siz[X]>siz[Y]){
			swap(X,Y);
		}
		rem[i].push_back(make_pair(X,make_pair(f[X],make_pair(siz[X],tof[X]))));
		rem[i].push_back(make_pair(Y,make_pair(f[Y],make_pair(siz[Y],tof[Y]))));
		f[X]=Y,siz[Y]+=siz[X],tof[X]=w;
		num++;
	}
	reverse(rem[i].begin(),rem[i].end());
	if(l==r){
		if(opt[l]==2){
			if(num==-1) cout<<0;
			else cout<<qp(qp(2,k),n-num);
			cout<<"\n";
		}
		del(i);
		return ;
	}
	solve(i*2,l,mid,num),solve(i*2+1,mid+1,r,num);
	del(i);
	rem[i].clear();
	rem[i].shrink_to_fit();
}
int rpos[1000005],rcnt;
signed main(){
	cin>>n>>q>>k;
	for(int i=1;i<=q;i++){
		cin>>opt[i];
		if(opt[i]==0){
			cin>>lv[i]>>rv[i]>>vv[i];
			lst[i]=i;
			rpos[++rcnt]=i;
		}
		else if(opt[i]==1){
			int pos; cin>>pos;
			pos=rpos[pos];
			add(1,1,q,lst[pos],i,make_pair(make_pair(lv[pos]-1,rv[pos]),vv[pos]));
			lst[pos]=i+1;
		}
	} 
	for(int i=1;i<=q;i++){
		if(opt[i]==0&&lst[i]==i){
			add(1,1,q,i,q,make_pair(make_pair(lv[i]-1,rv[i]),vv[i]));
		}
	}
	for(int i=0;i<=n;i++) f[i]=i,siz[i]=1;
	solve(1,1,q,0);
	return 0;
}
```
