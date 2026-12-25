小性质：在端点一定的情况下，区间或值得取值只有 $\log_2 a_i$ 个。

考虑分块，通过递推可以处理出块内长度为 $k$ 的最大或值，可以参考 [P3794 签到题IV](https://www.luogu.com.cn/problem/P3794)。

要处理出在这个块内，以第一个数为左端点的答案和以最有一个数为右端点的答案，这样就处理出所有答案在块内的答案，求答案时只需要二分一下即可。

当答案跨块时，枚举左端点所在的块，从右往左枚举块，像上文一样处理出以这个块最后一个数的下一个数为左端点的答案以及所属区间，因为或值是单调递增的，所以可以用双指针枚举答案。

卡常小技巧：面对数据调整块长。

```cpp
#include <iostream>
using namespace std;
const int N=5e4+5;
const int K=300;
const int inf=0x3f3f3f3f;
int n,m,V,a[N],ans=inf,M=290;
int L[N],R[N],pos[N];
struct que{
	int opt,x,y;
}Q[N];
struct node{
	int l,r,d;
}q[65],cnt[65];
struct join{
	int tot;
	node p[32];
};
struct block{
	int res[K],now;
	join s,t;
}bl[K];
inline void build(int i){
	bl[i].now=bl[i].s.tot=bl[i].t.tot=0;
	for(int j=0;j<=R[i]-L[i]+1;j++)bl[i].res[j]=-1;
	for(int j=L[i];j<=R[i];j++){
		bl[i].now|=a[j];
		int len=0;
		q[++len]={j,j,a[j]};
		for(int k=1;k<=bl[i].s.tot;k++){
			if((a[j]|bl[i].s.p[k].d)==q[len].d)q[len].l=bl[i].s.p[k].l;
			else q[++len]=bl[i].s.p[k];
			q[len].d|=a[j];
		}
		bl[i].s.tot=len;
		for(int k=1;k<=bl[i].s.tot;k++){
			bl[i].s.p[k]=q[k];
			bl[i].res[j-q[k].r+1]=max(bl[i].res[j-q[k].r+1],q[k].d);
		}
	}
	for(int j=R[i];j>=L[i];j--){
		int len=0;
		q[++len]={j,j,a[j]};
		for(int k=1;k<=bl[i].t.tot;k++){
			if((a[j]|bl[i].t.p[k].d)==q[len].d)q[len].r=bl[i].t.p[k].r;
			else q[++len]=bl[i].t.p[k];
			q[len].d|=a[j];
		}
		bl[i].t.tot=len;
		for(int k=1;k<=bl[i].t.tot;k++)bl[i].t.p[k]=q[k];
	}
	for(int j=1;j<=R[i]-L[i]+1;j++){
		bl[i].res[j]=max(bl[i].res[j],bl[i].res[j-1]);
	}
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin >>n>>m;
	for(int i=1;i<=n;i++)cin >>a[i];
	int cur=0;
	for(int i=1;i<=m;i++){
		cin >>Q[i].opt;
		if(Q[i].opt==1)cin >>Q[i].x>>Q[i].y,cur++;
		else cin >>Q[i].x;
	}
	if(cur>=(m/4)*3)M=180;
	V=(n-1)/M+1;
	for(int i=1;i<=V;i++){
		L[i]=R[i-1]+1;
		R[i]=i*M;
	}
	R[V]=n;
	for(int i=1;i<=V;i++){
		for(int j=L[i];j<=R[i];j++)pos[j]=i;
	}
	for(int i=1;i<=V;i++)build(i);
	for(int t=1;t<=m;t++){
		int opt=Q[t].opt,x=Q[t].x,y=Q[t].y;
		cin >>opt;
		if(opt==1){
			cin >>x>>y;
			a[x]=y;
			build(pos[x]);
		}else{
			cin >>x;
			ans=inf;
			for(int i=1;i<=V;i++){
				int l=1,r=min(R[i]-L[i]+1,ans-1);
				while(l<=r){
					int mid=l+r>>1;
					if(bl[i].res[mid]>=x){
						r=mid-1;
						ans=min(ans,mid);
					}else l=mid+1;
				}
			}
			int tot=0;
			for(int i=V;i>=1;i--){
				int len=0;
				for(int j=1;j<=bl[i+1].t.tot;j++)q[++len]=bl[i+1].t.p[j];
				for(int j=1;j<=tot;j++){
					q[++len]=cnt[j];
					q[len].d|=bl[i+1].now;
				}
				tot=0;
				for(int j=1;j<=len;j++){
					if(q[j].d==cnt[tot].d&&tot)cnt[tot].r=q[j].r;
					else cnt[++tot]=q[j];
				}
				for(int j=1,k=bl[i].s.tot;j<=tot;j++){
					while(k>=2&&(bl[i].s.p[k-1].d|cnt[j].d)>=x)k--;
					if((bl[i].s.p[k].d|cnt[j].d)>=x){
						ans=min(ans,cnt[j].l-bl[i].s.p[k].r+1);
					}
				}
			}
			if(ans==inf)cout <<-1<<"\n";
			else cout <<ans<<"\n";
		}
	}
	return 0;
}
```
