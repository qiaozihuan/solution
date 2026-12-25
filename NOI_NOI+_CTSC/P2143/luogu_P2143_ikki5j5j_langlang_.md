首先一种同边权加入的数量一定是不变的。

那么分别对每种边权考虑，在这一种边权中，一定是把几个连通块连接起来，我们可以把连通快看成一个节点，然后把通过这一种边权连接起来后的图看成一个最小生成森林，因为有可能有多个树，只要对每棵树进行一次最小生成树计数就行了，可以使用矩阵数定理。

另外如果没有最小生成树是需要特判的，原因稍微自行体会一下。

代码不太好些，这边贴一下我丑陋的代码：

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
const int N=105,M=1005;
const int mod=31011;
int n,m,a[N][N],st=1,mp[N],fvis[M];
int DET(int n){
	int ans=1;
	for(int i=1;i<n;++i){
		int L=i;
		for(int j=i+1;j<n;++j)if(a[j][i]>a[L][i])L=j;
		if(L!=i)swap(a[i],a[L]),ans=-ans;
		for(int j=i+1;j<n;++j){
			while(a[j][i]){
				int K=a[i][i]/a[j][i];
				for(int k=i;k<n;++k)a[i][k]=(a[i][k]-K*a[j][k]%mod+mod)%mod;
				swap(a[i],a[j]),ans=-ans;
			}
		}
		ans=ans*a[i][i]%mod;
	}return (ans+mod)%mod;
}
struct Side{
	int u,v,w;
	bool operator<(const Side &b)const{return this->w<b.w;}
}s[M];
int dad[N];
int find(int x){return x==dad[x]?x:dad[x]=find(dad[x]);}
int dad2[N];
int find2(int x){return x==dad2[x]?x:dad2[x]=find2(dad2[x]);}
signed main(){
	n=read(),m=read();
	for(int i=1;i<=m;++i)s[i]={read(),read(),read()};
	sort(s+1,s+m+1);
	int ans=1;
	for(int i=1;i<=n;++i)dad[i]=dad2[i]=i;
	int area=n;
	for(int i=1;i<=m;++i){
		int fu=find2(s[i].u),fv=find2(s[i].v);
		if(fu!=fv)dad2[fu]=fv,--area;
		if(s[i].w!=s[i+1].w){
			for(int j=st;j<=i;++j){
				if(fvis[j])continue;
				memset(mp,0,sizeof mp);
				memset(a,0,sizeof a);
				int cnt=0;
				int val=find2(s[j].u);
				for(int k=st;k<=i;++k){
					if(find2(s[k].u)==val){
						fvis[k]=1;
						int u=find(s[k].u),v=find(s[k].v);
						u=mp[u]?mp[u]:mp[u]=++cnt;
						v=mp[v]?mp[v]:mp[v]=++cnt;
						++a[u][u],++a[v][v],--a[u][v],--a[v][u];
					}
				}
				ans=ans*DET(cnt)%mod;
			}
			for(int j=1;j<=n;++j)dad[j]=dad2[j];
			st=i+1;
			memset(fvis,0,sizeof fvis);
		}
	}
	if(area==1)printf("%lld\n",ans);
	else puts("0");
	return 0;
}

```
