#### 前言

昨天 ACM 的 $1012$，赛时对内没人会，我写了个假算洛谷上跑了 $60$ 分。

#### 思路

考虑用并查集，发现我们要统计在 $d$ 张图上父亲都相同的点对个数即可。具体的，我们可以将每个点在各个图上的父亲 `hash` 保存起来。设一种 `hash` 值的个数为 $cnt$，显然，同种 `hash` 值对答案的贡献为 $cnt^2$。对于每个加边操作，我们维护联通快，然后启发式合并，对于我们修改的每个点，显然它只会被改变一个父亲，这样我们就可以直接改变 `hash` 值，算答案了。

代码不难写。


```cpp
#include<bits/stdc++.h>
#define int unsigned long long
using namespace std;
inline int read(){
	int x=0;bool f=0;char ch=getchar();
	while(ch<'0'||ch>'9')f^=(ch=='-'),ch=getchar();
	while('0'<=ch&&ch<='9')x=(x<<1)+(x<<3)+(ch^48),ch=getchar();
	return f?-x:x;
}
const int Maxn=5005,base=1313131;
int d,n,q;
int f[Maxn][205];
int ha[Maxn],a[205];
vector<int>s[Maxn][205];
unordered_map<int,int>sum;
int ans=0;
inline void change(int Ha,int p){
//	if(p>0)printf("vv:%llu\n",sum[Ha]);
	ans-=sum[Ha]*sum[Ha];
	sum[Ha]+=p;
	ans+=sum[Ha]*sum[Ha];
}
int pw[205];
signed main(){srand(time(0));
	d=read();n=read();q=read();pw[0]=1;
	for(int i=1;i<=d;i++)a[i]=rand();
	for(int i=1;i<=n;i++){
		for(int j=1;j<=d;j++)f[i][j]=i,s[i][j].push_back(i),ha[i]=ha[i]+a[j]*i;
		change(ha[i],1);
	}
	while(q--){
		int u=read(),v=read(),w=read();
		if(f[u][w]==f[v][w]){
			printf("%llu\n",ans);
			continue;
		}u=f[u][w];v=f[v][w];
		if(s[u][w].size()<s[v][w].size())swap(u,v);
//		printf("dd:%llu %llu\n",u,v);
		for(int p:s[v][w]){
			change(ha[p],-1);
			ha[p]-=a[w]*(v-u);
			change(ha[p],1);
			f[p][w]=u;
			s[u][w].push_back(p);
//			printf("fa[%llu][%llu]=%llu\n",p,w,f[p][w]);
		}s[v][w].clear();
		printf("%llu\n",ans);
	}
	return 0;
}
```
