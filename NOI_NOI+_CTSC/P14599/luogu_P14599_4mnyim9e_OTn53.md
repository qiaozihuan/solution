题目传送门：[P14599 CF1093F 加强版](https://www.luogu.com.cn/problem/P14599)。

设 $f_{i,j}$ 表示已经填了前 $i$ 个位置且第 $i$ 个位置填的数为 $j$ 的方案数，设 $g_i=\sum f_{i,j}$。

首先 $f_i=g_{i-1}$，如果从 $i$ 位置能使用 $len$ 个 $j$ 覆盖，那么还需要减去一些情况及 $g_{i-len}-f_{i-len,j}$。

简单观察，就可以得到在 $f_{i}$ 中所有 $j$ 的 dp 值**最多只有两种**，而且**最多就一个特别的**。

那么我们就可以使用两个数组表示出整个 $f$，然后使用 multiset+map 维护一下 $[i-len+1,i]$ 的取值，然后大分讨一下即可，具体的可以看代码。

::::info[暴力 dp]
```cpp
#include<bits/stdc++.h>
#define int long long
#define double long double
using namespace std;
const int N=1e5+10,M=110,mod=998244353;
int f[N][M],g[N],n,m,len,a[N],cnt[N][M]; 
inline int read(){
	char c=getchar();
	int f=1,ans=0;
	while(c<48||c>57) f=(c==45?f=-1:1),c=getchar();
	while(c>=48&&c<=57) ans=(ans<<1)+(ans<<3)+(c^48),c=getchar();
	return ans*f;
}
main(){
	n=read(),m=read(),len=read();
	for (int i=1;i<=n;i++){
		a[i]=read();
		for (int j=1;j<=m;j++) cnt[i][j]=cnt[i-1][j]+(a[i]==-1||a[i]==j);
	}
	g[0]=1; 
	for (int i=1;i<=n;i++)
		for (int j=1;j<=m;j++) if (a[i]==j||a[i]==-1){
			f[i][j]=g[i-1];
			if (i>=len&&cnt[i][j]-cnt[i-len][j]==len) f[i][j]=(f[i][j]-(g[i-len]-f[i-len][j]+mod)%mod+mod)%mod; 
			g[i]=(g[i]+f[i][j])%mod;
		}
	cout <<g[n];
    return 0;
}
```
::::

::::info[正解做法]

```cpp
#include<bits/stdc++.h>
#define int long long
#define double long double
using namespace std;
const int N=2e6+10,mod=1e9+7;
int fwz[N],fz1[N],fz2[N],g[N],n,m,len,a[N];
inline int get(int i,int j){
	if (i==0) return 0;
	if (fwz[i]==j) return fz1[i];
	return fz2[i];
} 
unordered_map<int,int>mp;set<int>s;
inline int read(){
	char c=getchar();
	int f=1,ans=0;
	while(c<48||c>57) f=(c==45?f=-1:1),c=getchar();
	while(c>=48&&c<=57) ans=(ans<<1)+(ans<<3)+(c^48),c=getchar();
	return ans*f;
}
main(){
	n=read(),m=read(),len=read();
	for (int i=1;i<=n;i++) a[i]=read();
	g[0]=1; 
	for (int i=1;i<=n;i++){
		mp[a[i]]++;
		if (mp[a[i]]==1) s.insert(a[i]);
		if (i>len){
			mp[a[i-len]]--;
			if (mp[a[i-len]]==0) s.erase(a[i-len]);
		}
		if (i<len){
			if (a[i]!=-1) fwz[i]=a[i],g[i]=fz1[i]=g[i-1];
			else g[i]=g[i-1]*m%mod,fz2[i]=g[i-1];
		}
		else{
			if (a[i]!=-1){
				if (s.size()>2){
					fwz[i]=a[i],g[i]=fz1[i]=g[i-1];
					continue;
				} 
				if (s.size()==1&&*s.begin()!=-1&&*s.begin()!=a[i]){
					fwz[i]=a[i],g[i]=fz1[i]=g[i-1];
					continue;
				}
				if (s.size()==2&&(*s.begin()!=-1||*(--s.end())!=a[i])){
					fwz[i]=a[i],g[i]=fz1[i]=g[i-1];
					continue;
				}
				fwz[i]=a[i],g[i]=fz1[i]=(g[i-1]-(g[i-len]-get(i-len,a[i])+mod)%mod+mod)%mod;
			}
			else{
				if (s.size()>2){
					g[i]=g[i-1]*m%mod,fz2[i]=g[i-1];
					continue;
				} 
				if (s.size()==1&&*s.begin()!=-1||s.size()==2&&*s.begin()==-1){
					int x=max(*s.begin(),*--s.end());
					fwz[i]=x,fz1[i]=(g[i-1]-(g[i-len]-get(i-len,x)+mod)%mod+mod)%mod,fz2[i]=g[i-1];
					g[i]=(g[i-1]*(m-1)%mod+fz1[i])%mod; 
				}
				else if (s.size()==1&&*s.begin()==-1){
					if (fwz[i-len]==0) fz2[i]=(g[i-1]-(g[i-len]-fz2[i-len]+mod)%mod+mod)%mod; 
					else fwz[i]=fwz[i-len],fz1[i]=(g[i-1]-(g[i-len]-fz1[i-len]+mod)%mod)%mod,fz2[i]=(g[i-1]-(g[i-len]-fz2[i-len]+mod)%mod+mod)%mod;
					if (i-len>0) g[i]=(g[i-1]*m%mod-g[i-len]*(m-1)%mod+mod)%mod;
					else g[i]=(g[i-1]*m%mod-g[i-len]*m%mod+mod)%mod;
				} 
				else{
					g[i]=g[i-1]*m%mod,fz2[i]=g[i-1];
				}
			}
		}
	}
	cout <<g[n];
    return 0;	
}
```

::::

注意模数与原版不同。
