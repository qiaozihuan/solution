## 思路

与 P5356 做法相同。

首先，注意到一个点子树内的点在 DFS 序上是连续的，于是，这道题的树上操作就可以转化为数列上的操作。

所以，$1$ 操作对应求区间 $k$ 小值，$2$ 操作对应区间加。

考虑分块，维护一下每个块内排好序的数组。

设 $B$ 为块长。

对于区间加，直接散块暴力拆开计算，整块记录 $tag$ 即可。时间复杂度 $O(\frac{n}{B}\log B)$。

然后看区间 $k$ 小值。

首先，二分答案。

这里有个优化，答案的上界和下界可以使用这个区间的最大值和最小值。

这样，问题就转化为了求一个区间有多少比他小的值。

由于块内的数是有序的，那就可以再二分查找一下。

对于散块来说，也是直接暴力就行。

时间复杂度 $O(\frac{n}{B}\log B\log V)$，$V$ 为值域。

最后，块长是个玄学的东西，取 $\sqrt{n}$ 时，过不了。

瞎调了一下，发现 $900$ 可以，但 $800$ 和 $1000$ 都不行。

## 代码


```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define ull unsigned long long
#define F(i,l,r) for(int i=l;i<=r;i++)
#define UF(i,r,l) for(int i=r;i>=l;i--)
#define p_q priority_queue
#define pb push_back
#define mk make_pair
#define pii pair<int,ll> 
#define ve vector
#define endl '\n'
#define fi first
#define se second
#define INF 0x3f3f3f3f
#define lowbit(x) (x&(-x))
int n,m,Len,dfn[100005],tot=0,a[100005],siz[100005];
int B,cnt,bol[100005],b[100005],st[100005],en[100005],tag[100005];//分块数组
ve<pii>tr[100005];
void dfs(int x,int sum){//预处理，把树的 dfs 序求出来
	tot++;
	dfn[x]=tot;
	a[tot]=sum;
	siz[x]=1;
	for(int i=0;i<tr[x].size();i++){
		dfs(tr[x][i].fi,sum+tr[x][i].se);
		siz[x]+=siz[tr[x][i].fi];
	}
}
int Lower_bound(int x,int y){//二分查找 x 块中比 y 小的数
	int l=st[x],r=en[x],ans=st[x]-1;
	if(b[l]>y) return 0;
	if(b[r]<y) return r-l+1;
	while(l<=r){
		int mid=(l+r)/2;
		if(b[mid]<=y){
			ans=mid;
			l=mid+1;
		}else r=mid-1;
	}
	return ans-st[x]+1;
}
bool check(int l,int r,int x,int k){//二分检查答案是否可行
	int cnt=0;
	if(bol[l]==bol[r]){
		for(int i=l;i<=r;i++){
			if(a[i]+tag[bol[i]]<x) cnt++;//比x小
		}
		return cnt<=k;
	}
	for(int i=l;i<=en[bol[l]];i++){
		if(a[i]+tag[bol[i]]<x) cnt++;
	}
	for(int i=st[bol[r]];i<=r;i++){
		if(a[i]+tag[bol[i]]<x) cnt++;
	}
	for(int i=bol[l]+1;i<bol[r];i++){
		cnt+=Lower_bound(i,x-tag[i]-1);//整块二分处理
	}
	return cnt<=k;
}
int main(){
	scanf("%d%d%d",&n,&m,&Len);
	for(int i=2;i<=n;i++){
		int x,y;
		scanf("%d%d",&x,&y);
		tr[x].pb(mk(i,y));
	}
	dfs(1,0);
	B=900;//玄学的块长
	cnt=ceil(1.0*n/B);
	for(int i=1;i<=cnt;i++){
		st[i]=(i-1)*B+1;
		en[i]=min(n,i*B);
		for(int j=st[i];j<=en[i];j++){
			b[j]=a[j];
			bol[j]=i;
		}
		sort(b+st[i],b+1+en[i]);
	}
	while(m--){
		int opt,l,r,k;
		scanf("%d%d%d",&opt,&l,&k);
		int Rr=siz[l];//把树上的结点转化到 dfs 序上
		l=dfn[l];
		r=l+Rr-1;
		if(opt==2){//散块暴力，整块记录tag
			if(bol[l]==bol[r]){
				for(int i=l;i<=r;i++) a[i]+=k;
				for(int i=st[bol[l]];i<=en[bol[l]];i++) b[i]=a[i];
				sort(b+st[bol[l]],b+en[bol[l]]+1);
			}else{
				for(int i=l;i<=en[bol[l]];i++) a[i]+=k;
				for(int i=st[bol[l]];i<=en[bol[l]];i++) b[i]=a[i];
				sort(b+st[bol[l]],b+en[bol[l]]+1);
				for(int i=st[bol[r]];i<=r;i++) a[i]+=k;
				for(int i=st[bol[r]];i<=en[bol[r]];i++) b[i]=a[i];
				sort(b+st[bol[r]],b+en[bol[r]]+1);
				for(int i=bol[l]+1;i<bol[r];i++) tag[i]+=k;
			}
		}else{
			if(r-l+1<k){//不足k个数
				puts("-1");
				continue;
			}
			int L=1e9,R=0;//优化
			if(bol[l]==bol[r]){
				for(int i=l;i<=r;i++){
					L=min(L,a[i]+tag[bol[i]]);
					R=max(R,a[i]+tag[bol[i]]);
				}
			}else{
				for(int i=l;i<=en[bol[l]];i++){
					L=min(L,a[i]+tag[bol[i]]);
					R=max(R,a[i]+tag[bol[i]]);
				}
				for(int i=st[bol[r]];i<=r;i++){
					L=min(L,a[i]+tag[bol[i]]);
					R=max(R,a[i]+tag[bol[i]]);
				}
				for(int i=bol[l]+1;i<bol[r];i++){
					L=min(L,b[st[i]]+tag[i]);
					R=max(R,b[en[i]]+tag[i]);
				}
			}
			k--;//排名=比他小的数+1
			int ans=-1;
			while(L<=R){
				int mid=(L+R)/2;
				if(check(l,r,mid,k)){
					ans=mid;
					L=mid+1;
				}else R=mid-1;
			}
			printf("%d\n",ans);
		}
	}
    return 0;
}
```
