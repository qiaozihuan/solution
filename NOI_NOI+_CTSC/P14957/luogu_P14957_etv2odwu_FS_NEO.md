CDQ 套 CDQ，终于有题了，写一下吧。

先排序，然后第一层 CDQ 时，我们记录归并好的数组中，哪些点在左侧，哪些点在右侧。进入第二层 CDQ，只需加个限制：只有在第一层 CDQ 位于左侧的点才能贡献，只有在第一层 CDQ 位于右侧的点才能统计答案。

```cpp
/*

		2026.1.8

  * Happy Zenith Noises *

*/
#include<bits/stdc++.h>
#define int long long
#define fi first
#define se second
#define pb push_back
#define RG register
using namespace std;
typedef pair<int,int>P;
const int MAXN=4000005,mod=998244353,inf=1e9+7;
int n,m,ans[MAXN];
int cnt,fk[MAXN];
struct node{
	int xx,x,y,z,id,op;
}a[MAXN],b[MAXN],c[MAXN];
struct BIT{
	int c[MAXN];
	void add(int x,int t){for(;x<MAXN;x+=(x&-x))c[x]+=t;}
	int ask(int x){int ans=0;for(;x;x-=(x&-x))ans+=c[x];return ans;}
}tr;
bool cmp(node x,node y){if(x.xx!=y.xx)return x.xx>y.xx;return x.id<y.id;}
void solve2(int l,int r){
	if(l==r)return ;
	int mid=(l+r)>>1;
	solve2(l,mid);solve2(mid+1,r);
	int tl=l,tr=mid+1;
	for(int i=l;i<=r;i++){
		if(tr==r+1||tl<=mid&&b[tl].y<=b[tr].y){
			if(b[tl].op==1)::tr.add(b[tl].z,1);
			c[i]=b[tl++];
		}
		else{
			if(b[tr].id&&b[tr].op==2)ans[b[tr].id]+=::tr.ask(b[tr].z);
			c[i]=b[tr++];
		}
	}
	for(int i=l;i<=mid;i++)if(b[i].op==1)::tr.add(b[i].z,-1);
	for(int i=l;i<=r;i++)b[i]=c[i];
}
void solve(int l,int r){
	if(l==r)return ;
	int mid=(l+r)>>1;
	solve(l,mid);solve(mid+1,r);
	int tl=l,tr=mid+1;
	for(int i=l;i<=r;i++){
		if(tr==r+1||tl<=mid&&a[tl].x>=a[tr].x)b[i]=a[tl++],b[i].op=(b[i].id==0);
		else b[i]=a[tr++],b[i].op=(b[i].id?2:0);
	}
	for(int i=l;i<=r;i++)a[i]=b[i];
	solve2(l,r);
}
int gt(int x){return cnt-(lower_bound(fk+1,fk+1+cnt,x)-fk)+1;}
signed main(){
	ios::sync_with_stdio(0);cin.tie(0),cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++)cin>>a[i].xx>>a[i].x>>a[i].y>>a[i].z;
	for(int i=1;i<=m;i++)cin>>a[i+n].xx>>a[i+n].x>>a[i+n].y>>a[i+n].z,a[i+n].id=i;
	for(int i=1;i<=n+m;i++)fk[++cnt]=a[i].xx,fk[++cnt]=a[i].x,fk[++cnt]=a[i].y,fk[++cnt]=a[i].z;
	sort(fk+1,fk+1+cnt);cnt=unique(fk+1,fk+1+cnt)-(fk+1);
	for(int i=1;i<=n+m;i++)a[i].xx=gt(a[i].xx),a[i].x=gt(a[i].x),a[i].y=gt(a[i].y),a[i].z=gt(a[i].z);
	sort(a+1,a+1+n+m,cmp);solve(1,n+m);
	for(int i=1;i<=m;i++)cout<<ans[i]<<"\n";
	return 0;
}
```
