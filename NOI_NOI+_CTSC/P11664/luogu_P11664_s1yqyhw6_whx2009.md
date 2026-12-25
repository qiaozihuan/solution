## 本题思路：
这道题难度不大（离散化需要特别注意，一步出问题直接调一天），我们可以知道一个有向无环的图只要除了一号节点的入度都大于等于一那么从一开始就一定能到所有节点。

我们考虑先离散化，然后求出合法区间。这是容易的，我们可以直接开一棵线段树，记录每个节点连向他的边中公司编号最大的，显然当前公司到除一号节点之外的其他节点被连边的最小编号之间是合法的。

处理完了合法区间，我们再分类讨论一下几种情况。首先我们现在要走的公司区间中间已经包含了一个好的区间，那么显然是不用移动直接就可以了。然后就是两者不相互包含，我们分讨合法区间在当前区间右边和左边的情况即可，在左边就只用移左端点，右边就是右端点直接扫描线就行。最后就是他被包含的情况，我们还是用扫描线，右端点从大到小排序，把比当前右端点右的合法线段左端点上打上贡献（这里自己推一下，也不难，想一想线段包含的情况合法线段的左右端点和需要线段的左右端点的大小关系），树状数组维护每一条要求的线段的左端点左边的点的贡献最小的值即可。
## 本题代码：
```cpp
#include<bits/stdc++.h>
#define int long long
#define mid (tr[p].l+tr[p].r)/2
using namespace std;
int b[400005];
struct f{int x,y,k;}a[400005];
vector<int>s[400005];
struct f1{int id,l,r,x;}c[400005];
bool cmp(f1 x,f1 y){return x.r<y.r;}
int dp[400005],dis[400005];
struct f2{int l,r,mi;}tr[400005*4];
void wei(int p){tr[p].mi=min(tr[p*2].mi,tr[p*2+1].mi);}
void jianshu(int p,int l,int r){
	tr[p].l=l,tr[p].r=r;
	if(l==r){tr[p].mi=0;return;}
	jianshu(p*2,l,mid),jianshu(p*2+1,mid+1,r);
	wei(p);
}
void xiugai(int p,int l,int k){
	if(tr[p].l==tr[p].r){tr[p].mi=k;return;}
	if(l<=mid) xiugai(p*2,l,k);
	if(l>mid) xiugai(p*2+1,l,k);
	wei(p);
}
int ans[400005];
int tr1[400005],cnt;
int suan(int p){return p&(-p);}
void add(int p,int k){for(int i=p;i<=cnt;i+=suan(i)) tr1[i]=min(tr1[i],k);}
int cha(int p){int ans=1e18;for(int i=p;i;i-=suan(i)) ans=min(ans,tr1[i]);return ans;}
bool cmp1(f1 x,f1 y){return x.l>y.l;}
signed main(){
	int n,m,p;cin>>n>>m>>p;
	for(int i=1;i<=m;i++){
		cin>>a[i].x>>a[i].y>>a[i].k;
		b[i]=a[i].k;
	}
	sort(b+1,b+1+m);jianshu(1,2,n);
	cnt=unique(b+1,b+1+m)-b-1;
	for(int i=1;i<=cnt;i++) tr1[i]=1e18;
	for(int i=1;i<=m;i++){
		a[i].k=lower_bound(b+1,b+1+cnt,a[i].k)-b;
		s[a[i].k].push_back(i);
	}
	int q;cin>>q;
	for(int i=1;i<=q;i++){cin>>c[i].l>>c[i].r>>c[i].x;c[i].id=i;}
	sort(c+1,c+1+q,cmp);
	for(int i=1;i<=cnt;i++){
		for(int j=0;j<s[i].size();j++){
			int r=a[s[i][j]].y;
			xiugai(1,r,i);
		}
		if(tr[1].mi!=0){dp[i]=tr[1].mi;}
		else dp[i]=1e18;
	}
	int l=1,mi=-1e18;
	for(int i=1;i<=q;i++){
		while(b[l]<=c[i].r&&l<=cnt){if(dp[l]!=1e18)mi=max(mi,b[dp[l]]);l++;}
		if(mi>=c[i].l) ans[c[i].id]=1;
		else if(c[i].l-mi<=c[i].x) ans[c[i].id]=1;
	}
	l=cnt;
	for(int i=q;i>=1;i--){
		while(b[l]>=c[i].r&&l){if(dp[l]!=1e18)add(dp[l],b[l]-b[dp[l]]);l--;}
		if(c[i].l<=b[cnt]){
			int id=lower_bound(b+1,b+1+cnt,c[i].l)-b;
			if(b[id]>c[i].l) id--;
			if(-c[i].r+c[i].l+cha(id)<=c[i].x) ans[c[i].id]=1;
		}
	}
	mi=1e18;sort(c+1,c+1+q,cmp1);l=cnt;
	for(int i=1;i<=q;i++){
		if(dp[l]==1e18) l=0;
		while(l>0&&b[dp[l]]>=c[i].l){mi=min(mi,b[l]);l--;if(dp[l]==1e18)l=0;}
		if(mi<=c[i].r) ans[c[i].id]=1;
		else if(mi-c[i].r<=c[i].x) ans[c[i].id]=1;
	}
	for(int i=1;i<=q;i++){
		if(ans[i]==1) cout<<"Yes"<<'\n';
		else cout<<"No"<<'\n';
	}
	return 0;
}
```
