~~省流：不卡常的 $n\sqrt n$ 跑不过根号老哥跑不过 $\dfrac{n^2}{w}$~~

---

我们考虑对 $p$ 进行根号分治。

若 $p > \sqrt V$，我们散块考虑直接暴力。对于整块，我们记录 $cnt_{i,j}$ 为 $i$ 在前 $j$ 块的出现次数。那么对于整块，我们直接从 $k$ 开始枚举，每次暴力跳 $x$ 的距离，同时判断这个值是否在值域限制内，是的话就加上整块内部关于这个数字的答案。

---

若 $p \leq \sqrt V$，由于 $p$ 的取值只有 $\sqrt V$ 种，所以我们考虑预处理 $p$ 不同值的情况。对于每个 $p$，我们考虑预处理出原序列模 $p$ 后的值。然后以值为第一关键字，下标为第二关键字排序。此处需要用桶排，不然就成 $O(n\sqrt n \log n)$ 的了。此时我们就能发现，原序列上 $[l,r]$ 中模 $p$ 的值为 $x$ 的在模完的序列上就是一段连续段了。我们可以通过二分来找到在这个序列上的左右端点。

我们现在来处理一下值域的限制，由于复杂度要求，所以使用值域分块。我们考虑在每个模 $p$ 的序列上维护一个 $sum_{i,j}$，代表在前 $i$ 个序列块有多少个数在前 $j$ 个值域块内。这个是一个二维前缀和，我们很容易通过差分来获得整块的答案。

剩下的就都是散块了，我们全部暴力枚举就行。不过这里有三层散块，分别是原序列散块、值域散块和在模 $p$ 后的序列上的散块。

---

有几个易错点说一下：

- 二分边界要注意，很容易写挂。
- 高维数组访问较慢，需要适当规划维度达到连续内存访问的效果。
- 值域分块的初始化不能只到序列最大值。

---

代码：
```cpp
#include<bits/stdc++.h>
#define limits 447
#define int unsigned int
#define max(a,b) (a>b?a:b)
#define min(a,b) (a<b?a:b)
using namespace std;
int n,m,type,a[100005],b[505][100005],t,siz,l[4005],r[4005],p[100005],cnt[200005][505];
int sum[505][505][505],maxn;
vector<int>vec[505];
inline int read(){
	int x=0,f=1;
	char ch=getchar();
	while(ch<48||ch>57){
		if(ch=='-')f=-1;
		ch=getchar();
	}
	while(ch>=48&&ch<=57){
		x=(x<<3)+(x<<1)+(ch^48);
		ch=getchar();
	}
	return x*f;
}
struct ValBlock{
	int t,siz,l[505],r[505],p[200005];
	void init(){
		siz=sqrt(200000);
		t=200000/siz;
		for(int i=1;i<=t;++i){
			l[i]=(i-1)*siz+1;
			r[i]=i*siz;
		}
		if(r[t]!=200000){
			t++;
			l[t]=r[t-1]+1;
			r[t]=200000;
		}
		for(int i=1;i<=t;++i){
			for(int j=l[i];j<=r[i];++j){
				p[j]=i;
			}
		}
	}
}blk;
int getleft(int id,int v,int k){
	int l1=1,r1=n,mid,ans=0;
	while(l1<=r1){
		mid=(l1+r1)>>1;
		if(a[b[v][mid]]%v<k||(a[b[v][mid]]%v==k&&b[v][mid]<id))l1=mid+1;
		else{
			ans=mid;
			r1=mid-1;
		}
	}
	if(a[b[v][ans]]%v==k)return ans;
	return 0;
}
int getright(int id,int v,int k){
	int l1=1,r1=n,mid,ans=0;
	while(l1<=r1){
		mid=(l1+r1)>>1;
		if(a[b[v][mid]]%v<k||(a[b[v][mid]]%v==k&&b[v][mid]<=id)){
			ans=mid;
			l1=mid+1;
		}
		else r1=mid-1;
	}
	if(a[b[v][ans]]%v==k)return ans;
	return 0;
}
int query_min(int x,int y,int x1,int y1,int v,int k){
	int ans=0;
	if(p[y]-p[x]<=1){
		for(int i=x;i<=y;++i){
			if(x1<=a[i]&&a[i]<=y1&&a[i]%v==k){
				ans++;
			}
		}
	}
	else{
		for(int i=x;i<=r[p[x]];++i){
			if(x1<=a[i]&&a[i]<=y1&&a[i]%v==k){
				ans++;
			}
		}
		for(int i=l[p[y]];i<=y;++i){
			if(x1<=a[i]&&a[i]<=y1&&a[i]%v==k){
				ans++;
			}
		}
		if(blk.p[y1]-blk.p[x1]<=1){
			for(int i=x1;i<=y1;++i){
				if(i%v==k){
					ans+=cnt[i][p[y]-1]-cnt[i][p[x]];
				}
			}
		}
		else{
			for(int i=x1;i<=blk.r[blk.p[x1]];++i){
				if(i%v==k){
					ans+=cnt[i][p[y]-1]-cnt[i][p[x]];
				}
			}
			for(int i=blk.l[blk.p[y1]];i<=y1;++i){
				if(i%v==k){
					ans+=cnt[i][p[y]-1]-cnt[i][p[x]];
				}
			}
			int l1=getleft(l[p[x]+1],v,k),r1=getright(r[p[y]-1],v,k);
			if(!l1||!r1)return ans;
			if(p[l1]==p[r1]){
				for(int i=l1;i<=r1;++i){
					if(blk.l[blk.p[x1]+1]<=a[b[v][i]]&&a[b[v][i]]<=blk.r[blk.p[y1]-1]){
						ans++;
					}
				}
			}
			else{
				for(int i=l1;i<=r[p[l1]];++i){
					if(blk.l[blk.p[x1]+1]<=a[b[v][i]]&&a[b[v][i]]<=blk.r[blk.p[y1]-1]){
						ans++;
					}
				}
				for(int i=l[p[r1]];i<=r1;++i){
					if(blk.l[blk.p[x1]+1]<=a[b[v][i]]&&a[b[v][i]]<=blk.r[blk.p[y1]-1]){
						ans++;
					}
				}
				ans+=sum[v][p[r1]-1][blk.p[y1]-1]-sum[v][p[r1]-1][blk.p[x1]]-sum[v][p[l1]][blk.p[y1]-1]+sum[v][p[l1]][blk.p[x1]];
			}
		}
	}
	return ans;
}
int query_max(int x,int y,int x1,int y1,int v,int k){
	int ans=0;
	if(p[x]==p[y]){
		for(int i=x;i<=y;++i){
			if(x1<=a[i]&&a[i]<=y1&&a[i]%v==k){
				ans++;
			}
		}
	}
	else{
		for(int i=x;i<=r[p[x]];++i){
			if(x1<=a[i]&&a[i]<=y1&&a[i]%v==k){
				ans++;
			}
		}
		for(int i=l[p[y]];i<=y;++i){
			if(x1<=a[i]&&a[i]<=y1&&a[i]%v==k){
				ans++;
			}
		}
		for(int i=k;i<=maxn;i+=v)if(x1<=i&&i<=y1)ans+=cnt[i][p[y]-1]-cnt[i][p[x]];
	}
	return ans;
}
signed main(){
	n=read(),type=read();
	for(int i=1;i<=n;++i){
		a[i]=read();
		maxn=max(maxn,a[i]);
	}
	m=read();
	siz=sqrt(n);
	t=n/siz;
	for(int i=1;i<=t;++i){
		l[i]=(i-1)*siz+1;
		r[i]=i*siz;
	}
	if(r[t]!=n){
		t++;
		l[t]=r[t-1]+1;
		r[t]=n;
	}
	for(int i=1;i<=t;++i){
		for(int j=l[i];j<=r[i];++j){
			p[j]=i;
		}
	}
	for(int i=1;i<=n;++i){
		for(int j=p[i];j<=t;++j){
			cnt[a[i]][j]++;
		}
	}
	blk.init();
	for(int i=1;i<=limits;++i){
		for(int j=1;j<=n;++j)vec[a[j]%i].push_back(j);
		int num=0;
		for(int j=0;j<i;++j){
			for(int k=0;k<vec[j].size();++k)b[i][++num]=vec[j][k];
			vec[j].clear();
		}
		for(int j=1;j<=n;++j){
			sum[i][p[j]][blk.p[a[b[i][j]]]]++;
		}
		for(int j=1;j<=t;++j){
			for(int k=1;k<=blk.t;++k){
				sum[i][j][k]+=sum[i][j-1][k];
			}
		}
		for(int j=1;j<=t;++j){
			for(int k=1;k<=blk.t;++k){
				sum[i][j][k]+=sum[i][j][k-1];
			}
		}
	}
	int ans=0;
	while(m--){
		int x=read(),y=read(),x1=read(),y1=read(),v=read(),k=read();
		x^=ans*type,y^=ans*type,x1^=ans*type,y1^=ans*type,v^=ans*type,k^=ans*type;
		if(v<=limits){
			ans=query_min(x,y,x1,y1,v,k);
			cout<<ans<<'\n';
		}
		else{
			ans=query_max(x,y,x1,y1,v,k);
			cout<<ans<<'\n';
		}
	}
	return 0;
}
```
