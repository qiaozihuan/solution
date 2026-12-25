选出恰好 $k$ 个空地，使它们构成恰好两个四连通块。两个块之间既不能重叠，也不能相邻，否则会合并成一个块。

发现 $n\le8$，$n^2\le64$。$64$ 容易提醒我们使用状压~~说了个滚木~~。

首先先把 $S_s$ 为大小为 $s$ 的连通块集合求出。一个连通块可以状压表示。因为 $k\le8$，所以连通块总数只有几万个。

然后枚举每一个大小为 $a$ 的集合，求它的拓展连通块 $\text{dil}$（就是加上自己的邻格）。然后枚举每一个大小为 $k-a$ 的集合，如果它和 $\text{dil}$ 没有交集，则保证了两个连通块不会合并，答案加一。

[1017 B，109 ms，目前最优解第一。](https://www.luogu.com.cn/record/301960446)

```cpp
#include<bits/stdc++.h>
using namespace std;
using ull=unsigned long long;
int dx[4]{0,1,0,-1},dy[4]{1,0,-1,0};
int n,k,ans;char g[10][10];vector<ull> S[10];
int main(){
	scanf("%d %d",&n,&k);
	for(int i=0;i<n;++i){
		scanf("%s",g+i);for(int j=0;j<n;++j)
		(g[i][j]^'.')||(S[1].push_back(1ull<<i*n+j),0);
	}for(int s=1;s<k-1;++s){
		auto &v1=S[s],&v2=S[s+1];
		for(ull m:v1) for(int c=0;c<n*n;++c)
			if(m>>c&1) for(int d=0;d<4;++d){
				int x=c/n+dx[d],y=c%n+dy[d];
				if(x<0||y<0||x>=n||y>=n||g[x][y]^'.') continue;
				ull b=1ull<<x*n+y;if(!(m&b)) v2.push_back(m|b);
			}
		sort(v2.begin(),v2.end());
		v2.erase(unique(v2.begin(),v2.end()),v2.end());
	}for(int a=1;a<=k/2;++a){
		auto &v1=S[a],&v2=S[k-a];ull M;
		for(int i=0;i<v1.size();++i){
			ull m=v1[i],dil=m;for(int c=0;c<n*n;++c)
			if(m>>c&1) for(int d=0;d<4;++d){
				int x=c/n+dx[d],y=c%n+dy[d];
				if(x>=0&&y>=0&&x<n&&y<n) dil|=1ull<<x*n+y;
			}for(int j=(a==k-a?i+1:0);j<v2.size();++j)
				ans+=!(dil&(M=v2[j]));
		}
	}printf("%d",ans);
	return 0;
}
```
