无聊缝合题。

我们称删去的 $s$ 在剩下的串中的出现为 $s'$。 分两种情况讨论，$s'$ 跨过断点，$s'$ 未跨过断点，因为是取 $\max$，所以算重无所谓。

先考虑简单的未跨过断点的情况，此时 $s'$ 一定完整出现在断点前或断点后，且具有单调性，直接二分长度 $len$，前后缀双哈希判断即可，复杂度 $O(n\log n)$。

再考虑跨过断点的情况，不难发现我们一定可以划分为 $aabb$ 的形式，然后就转化为了 [P1117 [NOI2016] 优秀的拆分 ](https://www.luogu.com.cn/problem/P1117)，稍微修改一下，把统计答案的差分改到线段树上区间取 $\max$，维护前端点和后端点两个线段树即可。最后拍下来所有的值，只需要枚举 $aabb$ 的 $ab$ 分割点再左右相加即可，复杂度 $O(n\ln n\log n)$。

写下上面那段话的人是啥被，注意到我们仅需要支持区间取 $\max$，且值域为 $O(n)$，仅需要把这 $n\ln n$ 条带权线段插到 vector 里面，按照权值从大到小扫，每次仅需赋值给未被赋值的点即可，用并查集维护即可做到 $O(\alpha n\ln n)$。

但是很烦，这题卡单哈希，map 常数极大，还要写一个哈希表，复杂度 $O(\alpha n\ln n)$，目前最优解。

```cpp
#include <cstdio>
#include <cstring>
#include <algorithm>
#include <vector>
using namespace std;

int n;
char c[100005];

namespace CaseA{
	#define mod 998244353
	#define md 1000000009
	#define M 999983
	#define ll long long

	int b1[100005];
	int b2[100005];
	int hs1[100005];
	int hs2[100005];

	struct Hash{
		int cnt;
		int h[999982];
		struct node{ll x;int v,nxt;}e[200005];
		inline int Find(ll x){
			for(int i=h[x%M];i;i=e[i].nxt)
				if(e[i].x==x) return e[i].v;
			return 0;
		}
		inline void add(ll x,int v){e[++cnt]={x,v,h[x%M]},h[x%M]=cnt;return ;}
		inline void clear(){
			for(int i=1;i<=cnt;i++) h[e[i].x%M]=0;
			cnt=0;
			return ;
		}
	}L,R;

	inline int get1(int l,int r){return (hs1[r]-1ll*hs1[l-1]*b1[r-l+1]%mod+mod)%mod;}
	inline int get2(int l,int r){return (hs2[r]-1ll*hs2[l-1]*b2[r-l+1]%md+md)%md;}
	inline ll get(int l,int r){return 1ll*get1(l,r)*M+get2(l,r);}
	
	inline bool check(int len){
		L.clear(),R.clear();
		for(int i=n-len+1;i>=1;i--) if(!R.Find(get(i,i+len-1))) R.add(get(i,i+len-1),i);
		for(int i=len;i<=n;i++) if(!L.Find(get(i-len+1,i))) L.add(get(i-len+1,i),i);
		for(int i=1;i<=n-len+1;i++){
			ll hs=get(i,i+len-1);
			if(L.Find(hs)>=i&&R.Find(hs)<=i+len-1) continue;
			return 1;
		}
		return 0;
	}

	inline int solve(){
		b1[0]=b2[0]=1;
		for(int i=1;i<=n;i++) b1[i]=1ll*b1[i-1]*137%mod,hs1[i]=(1ll*hs1[i-1]*137+c[i])%mod;
		for(int i=1;i<=n;i++) b2[i]=1ll*b2[i-1]*2333%md,hs2[i]=(1ll*hs2[i-1]*2333+c[i])%md;
		int l=1,r=n/2,mid,ans=0;
		while(l<=r){
			mid=(l+r)>>1;
			if(check(mid)) ans=mid,l=mid+1;
			else r=mid-1;
		}
		return ans;
	}
}

namespace CaseB{

	char s[100005];
	char t[100005];
	int lg[100005];
	int sa1[100005];
	int rk1[100005];
	int ht1[100005];
	int sa2[100005];
	int rk2[100005];
	int ht2[100005];
	int mn1[18][100005];
	int mn2[18][100005];

	inline void SA(char s[],int sa[]){
		int m=122;
		int x[100005]={0};
		int y[100005]={0};
		int c[100005]={0};
		for(int i=1;i<=n;i++) c[x[i]=s[i]]++;
		for(int i=2;i<=m;i++) c[i]+=c[i-1];
		for(int i=n;i;i--) sa[c[x[i]]--]=i;
		for(int k=1;k<=n;k*=2){
			int cnt=0;
			for(int i=n-k+1;i<=n;i++) y[++cnt]=i;
			for(int i=1;i<=n;i++) if(sa[i]>k) y[++cnt]=sa[i]-k;
			for(int i=1;i<=m;i++) c[i]=0;
			for(int i=1;i<=n;i++) c[x[i]]++;
			for(int i=2;i<=m;i++) c[i]+=c[i-1];
			for(int i=n;i;i--) sa[c[x[y[i]]]--]=y[i],y[i]=0;
			swap(x,y);
			x[sa[1]]=cnt=1;
			for(int i=2;i<=n;i++)
				x[sa[i]]=cnt+=!(y[sa[i-1]]==y[sa[i]]&&y[sa[i-1]+k]==y[sa[i]+k]);
			if(cnt==n) break;
			m=cnt;
		}
		return ;
	}
	
	inline void initlcp(char s[],int sa[],int rk[],int ht[]){
		int k=0;
		for(int i=1;i<=n;i++) rk[sa[i]]=i;
		for(int i=1;i<=n;i++){
			if(rk[i]==1) continue;
			if(k) k--;
			int j=sa[rk[i]-1];
			while(i+k<=n&&j+k<=n&&s[i+k]==s[j+k]) k++;
			ht[rk[i]]=k;
		}
		return ;
	}
	
	inline int get1(int l,int r){
		int len=lg[r-l+1];
		return min(mn1[len][l],mn1[len][r-(1<<len)+1]);
	}
	
	inline int get2(int l,int r){
		int len=lg[r-l+1];
		return min(mn2[len][l],mn2[len][r-(1<<len)+1]);
	}

	struct node{
		int a[100005];
		int fa[100005];
		int vl[100005];
		int sz[100005];
		vector <pair <int,int> > g[100005];
		inline int Find(int x){return fa[x]==x?x:fa[x]=Find(fa[x]);}
		inline void work(){
			for(int i=1;i<=n+1;i++) fa[i]=vl[i]=i,sz[i]=1;
			for(int i=n;i>=1;i--){
				int s=g[i].size()-1;
				for(int j=0;j<=s;j++){
					int u=Find(g[i][j].first),l=vl[u],r=g[i][j].second;
					while(l<=r){
						a[l]=i;
						int v=Find(l+1),rr=vl[v];
						if(sz[v]>sz[l]) fa[u]=v,sz[v]+=sz[l];
						else fa[v]=u,sz[u]+=sz[v],vl[u]=rr;
						u=Find(l),l=vl[u];
					}
				}
			}
			return ;
		}
	}t1,t2;

	inline int solve(){
		memcpy(s,c,sizeof(c));
		for(int i=2;i<=n;i++) lg[i]=lg[i>>1]+1;
		for(int i=1;i<=n;i++) t[i]=s[n-i+1];
		SA(s,sa1);
		SA(t,sa2);
		initlcp(s,sa1,rk1,ht1);
		initlcp(t,sa2,rk2,ht2);
		for(int i=1;i<=n;i++) mn1[0][i]=ht1[i],mn2[0][i]=ht2[i];
		for(int j=1;j<=lg[n];j++){
			for(int i=1;i+(1<<j)-1<=n;i++)
				mn1[j][i]=min(mn1[j-1][i],mn1[j-1][i+(1<<(j-1))]),
				mn2[j][i]=min(mn2[j-1][i],mn2[j-1][i+(1<<(j-1))]);
		}
		for(int len=1;len<=n;len++){
			for(int i=len;i<=n;i+=len){
				if(i+len>n) continue;
				int j=i+len;
				int s1=get1(min(rk1[i],rk1[j])+1,max(rk1[i],rk1[j]));
				int s2=get2(min(rk2[n-i+1],rk2[n-j+1])+1,max(rk2[n-i+1],rk2[n-j+1]));
				if(s1+s2<=len) continue;
				int l=max(j-s2,i);
				int r=min(i+s1-1,j-1);
				t1.g[len].push_back({l-len+1,r-len+1});
				t2.g[len].push_back({l+len,r+len});
			}
		}
		t1.work(),t2.work();
		int mx=0;
		for(int i=1;i<n;i++) mx=max(mx,t2.a[i]+t1.a[i+1]);

		return mx;
	}
}

signed main(){
	scanf("%s",c+1);
	n=strlen(c+1);
	printf("%d\n",max(CaseA::solve(),CaseB::solve()));

	return 0;
}
```
