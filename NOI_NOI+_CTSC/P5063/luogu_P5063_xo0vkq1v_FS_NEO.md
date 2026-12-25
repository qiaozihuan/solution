简单分块，口胡十分钟，卡常一整天。

***

先假设线段树是满二叉树，这种情况我们可以对每层分块，因为同层节点代表的区间长度都是一样的。

考虑其他情况，我们手模一下，发现所有节点代表的区间的不同的长度只有 $\log n$ 种。于是我们可以讲长度相同的区间放一起，然后分别分块。

具体的，对于同长度的 $cnt$ 个区间，我们每 $\sqrt{cnt}$ 分一块。修改时，未被完全覆盖的节点拉出来单独处理，然后暴力重构该点所在的块。其余点的变化值都是相等的，于是我们整块打 tag，散点暴力重构。查询时类似。

使用归并排序时间复杂度大致是 $O(m \sqrt{n} \log n)$，但我不会实现常数小的归并排序，于是使用了 sort。实测可以通过。

***

下面是一些卡常要点：

* 对于确定长度的 vector，要先 assign 一下；
* 单点修改不要 sort 重构整块；
* 使用 lower_bound 代替手写二分；
* 对于长度特别小的序列，暴力扫一遍而不是使用二分。

代码巨大难写，吐了。
```cpp
/*

		2025.10.10

  * Happy Zenith Noises *

*/
#include<bits/stdc++.h>
#define _int long long
#define fi first
#define se second
#define pb emplace_back
#define RG register
#define min(x,y) (x>y?y:x)
#define max(x,y) (x>y?x:y)
using namespace std;
const int MAXN=100005,mod=1e9+7;
const _int inf=0x3f3f3f3f;
int n,m;
int cnt,b[MAXN];
vector<int>ta[MAXN];    
const int LEN=3;
struct node{
	int cnt,tot,len,lll;
	vector<int>l,r,rev,L,R;
	vector<_int>w,d,st[2005];
	void init(){
		len=max(3ll,pow(cnt,0.42)+1);
		d.assign(cnt+5,0);w.assign(cnt+5,0);l.resize(cnt+5),r.resize(cnt+5),rev.resize(cnt+5);
		L.resize(cnt+5),R.resize(cnt+5);
	}
	void split(){
		for(int i=1;i<=cnt;i++){
			if(L[(i-1)/len+1]==0)L[(i-1)/len+1]=i;
			R[(i-1)/len+1]=i;rev[i]=(i-1)/len+1;
		}
		while(L[tot+1])tot++;
	}
	inline void rebuild(int x,_int op,_int rv){
		vector<_int>ta;
		if(op!=-inf){
			bool flag=0,flag2=0;
			for(auto i:st[x]){
				if(i>=rv&&!flag2)ta.emplace_back(rv),flag2=true;
				if(!(i^op)&&!flag)flag=true;
				else ta.emplace_back(i);
			}
			if(!flag2) ta.emplace_back(rv);
			swap(ta,st[x]);
		}
		else{
			st[x].clear();st[x].resize(R[x]-L[x]+1);
			for(register int i=L[x];i<=R[x];i++)st[x][i-L[x]]=w[i];
			sort(st[x].begin(),st[x].end());
		}
	}
	inline void _add(int tl,int tr,_int t,int ll){
		_int tmp=w[ll];
		w[ll]+=(min(r[ll],tr)-max(l[ll],tl)+1)*t;
		rebuild(rev[ll],tmp,w[ll]);
	}
	inline void add(int tl,int tr,_int t){
		int ll=0,rr=0;
		if(cnt<=LEN){
			for(int i=1;i<=cnt;i++)if(r[i]>=tl){ll=i;break;}
			if(ll==0)return ;
			for(int i=1;i<=cnt;i++)if(l[i]<=tr)rr=i;
		}
		else{
			auto ttt=lower_bound(r.begin()+1,r.begin()+1+cnt,tl);
			if(ttt==r.end())return ;
			ll=ttt-r.begin();
			rr=prev(upper_bound(l.begin()+1,l.begin()+1+cnt,tr))-l.begin();
		}
		if(ll>rr||l[rr]>tr)return ;
		if(ll==rr)_add(tl,tr,t,ll);
		else{
			_add(tl,tr,t,ll);_add(tl,tr,t,rr);
			ll++,rr--;
			if(ll>rr)return ;
			int www=lll*t;
			if(rev[ll]==rev[rr]){
				for(int i=ll;i<=rr;i++)w[i]+=www;
				rebuild(rev[ll],-inf,inf);
			}
			else{
				for(int i=ll;rev[i]==rev[ll];i++)w[i]+=www;rebuild(rev[ll],-inf,inf);
				for(int i=rr;rev[i]==rev[rr];i--)w[i]+=www;rebuild(rev[rr],-inf,inf);
				for(int i=rev[ll]+1;i<rev[rr];i++)d[i]+=www;
			}
		}
	}
	int ask(int tl,int tr,_int x){
		int s=0,ll=0,rr=0;
		if(cnt<=LEN){
			for(int i=1;i<=cnt;i++)if(l[i]>=tl){ll=i;break;}
			if(ll==0)return 0;
			for(int i=cnt;i>=1;i--)if(r[i]<=tr){rr=i;break;}
		}
		else{
			auto ttt=lower_bound(l.begin()+1,l.begin()+1+cnt,tl);
			if(ttt==l.end())return 0;
			ll=ttt-l.begin();
			rr=prev(upper_bound(r.begin()+1,r.begin()+1+cnt,tr))-r.begin();	
		}
		if(r[rr]>tr||rr<ll)return 0;
		if(rev[ll]==rev[rr]){
			for(int i=ll;i<=rr;i++)s+=(w[i]+d[rev[ll]]<=x);
			return s;
		}
		else{
			for(int i=ll;i<=R[rev[ll]];i++) s+=w[i]+d[rev[ll]]<=x;
			for(int i=L[rev[rr]];i<=rr;i++) s+=(w[i]+d[rev[rr]]<=x);
			for(int i=rev[ll]+1;i<rev[rr];i++)s+=upper_bound(st[i].begin(),st[i].end(),x-d[i])-st[i].begin(); 
			return s;
		}
	}
}a[105];
void build(int x,int l,int r){
	ta[r-l+1].pb(l);
	if(l==r)return ;
	int mid=(l+r)>>1;
	build(x*2,l,mid);
	build(x*2+1,mid+1,r);
}
signed main(){
	ios::sync_with_stdio(0);cin.tie(nullptr);
	cin>>n>>m;
	build(1,1,n);
	for(register int i=1;i<=n;i++){
		if(ta[i].size()){
			sort(ta[i].begin(),ta[i].end());
			cnt++,a[cnt].cnt=ta[i].size(),a[cnt].lll=i,a[cnt].init();
			for(register int j=0;j<ta[i].size();j++)a[cnt].l[j+1]=ta[i][j],a[cnt].r[j+1]=ta[i][j]+i-1;
			a[cnt].split();
			for(register int j=1;j<=a[cnt].tot;j++)a[cnt].rebuild(j,-inf,inf);
		}
	}
	for(register int ii=1;ii<=m;ii++){
		int op,l,r,x;cin>>op>>l>>r>>x;
		if(op==1)for(register int i=1;i<=cnt;i++){
			if(a[i].l[1]<=r&&a[i].r[a[i].cnt]>=l)a[i].add(l,r,x);
		}
		else{
			int ans=0;
			for(register int i=1;i<=cnt;i++)if(a[i].l[1]<=r&&a[i].r[a[i].cnt]>=l)ans+=a[i].ask(l,r,x);
			cout<<ans<<'\n';
		}
	}
	return 0;
}
```
