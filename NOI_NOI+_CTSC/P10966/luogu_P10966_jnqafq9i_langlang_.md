这道题四边形不等式的做法，建议先学会模板再看。

首先这道题不难想到 $n^2$ 的 dp，定义 $p_i$ 为 $s$ 的前缀和，$f_i$ 为前 $i$ 个数的答案，枚举从哪开始时一样的即可，式子为 $f_i=\min_{0\le j\le i-k}{f_j+p_i-p_j-(i-j)\times s_{j+1}} $。

记 $w(i,j)=p_i-p_j-(i-j)\times s_{j+1}$ ，不难证明 $w(i,j+1)+w(i+1,j)\ge w(i,j)+w(i+1,j+1)$ ，展开即证。

这意味着这个 dp 满足决策单调性，用队列维护最优决策即可，对于每个 $i$ 当在考虑他作为谁的最优决策时，只需要注意那个数必须大于等于 $i+k$ 即可。

这道题还是比较吃细节的，提供一下我写的代码：

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
inline int read(){
	int f=1,n=0;
	char c=getchar();
	while(c<'0'||c>'9'){
		if(c=='-')f=-1;
		c=getchar();
	}
	while(c>='0'&&c<='9')n=n*10+c-'0',c=getchar();
	return n*f;
}
void chkmax(int &a,int b){a=max(a,b);}
void chkmin(int &a,int b){a=min(a,b);}
const int N=5e5+5;
int n,k,a[N],s[N];
int f[N];
int x[N],l[N],r[N],lt,rt;
#define F(i,j) (f[j]+s[i]-s[j]-(i-j)*a[j+1])
int binary_search(int l,int r,int x,int i){
	int ans=r+1;
	while(l<=r){
		int mid=l+r>>1;
		if(F(mid,i)<=F(mid,x))ans=mid,r=mid-1;
		else l=mid+1;
	}
	return ans;
}
signed main(){
	int T=read();
	while(T--){
		n=read(),k=read();
		for(int i=1;i<=n;++i)a[i]=read(),s[i]=s[i-1]+a[i];
		lt=rt=1;x[1]=0,l[1]=k,r[1]=n;
		memset(f,0x3f,sizeof f);
		f[0]=0;
		for(int i=1;i<=n;++i){
			while(lt<=rt&&r[lt]<i)++lt;
			if(i<l[lt])continue;
			f[i]=F(i,x[lt]);
			int L=n+1;
			while(lt<=rt){
				if(r[rt]<i+k)break;
				int ll=max(l[rt],i+k);
				if(l[rt]>=i+k&&F(l[rt],i)<=F(l[rt],x[rt]))L=l[rt--];
				else if(F(r[rt],i)>F(r[rt],x[rt]))break;
				else{
					int w=binary_search(ll,r[rt],x[rt],i);
					r[rt]=w-1,L=w;
					break;
				}
			}
			if(L<=n)x[++rt]=i,l[rt]=L,r[rt]=n;
		}
		printf("%lld\n",f[n]);
	}
	return 0;
}

```
