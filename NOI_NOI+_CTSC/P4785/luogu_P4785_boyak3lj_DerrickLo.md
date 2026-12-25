来个简单点的做法。

先从 $\dfrac{i}{2}$ 向 $i$ 连边，考虑从 $1$ 到 $n$ 确定每个数，我们发现一个数最终的取值只可能有三种：

- 这个数的左右儿子
- 这个数的祖先
- 这个数的祖先的另一个儿子

显然这三种数的个数之和只有 $\mathcal O(\log n)$ ，所以考虑枚举这些所有数，我们记 $f_i$ 表示现在 $i\rightarrow \dfrac{i}{2}$ 这条边是否必选或者必不选，然后我们发现这三种情况实际上都只是要求了一些点的 $f_i$ 不为 $1$ 或者不为 $0$，那么我们就可以求出这些值能不能取到，找到最小值后再更新一下 $f$ 即可。

时间复杂度 $\mathcal O(n\log n)$，代码很短，跑的也很快。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,a[200005],fa[200005],b[200005],vis[200005],pos[200005];
int f[200005];
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++)cin>>a[i],fa[i]=i/2,pos[a[i]]=i,vis[i]=-1;
	for(int i=1;i<=n;i++){
		int minx=b[i]?1e18:a[i],op=-1;
		if(i*2<=n&&vis[i*2+1]!=1)if(minx>a[i*2])minx=a[i*2],op=0;
		if(i*2+1<=n)if(minx>a[i*2+1])minx=a[i*2+1],op=0;
		int now=fa[i],lst=i;
		while(now){
			if((lst&1)&&!b[now*2]&&vis[lst]!=0&&vis[lst^1]!=0)if(minx>a[now*2])minx=a[now*2],op=2;
			if((lst&1)&&vis[lst^1]==1)break;if(vis[lst]==0)break;
			if(!b[now])if(minx>a[now])minx=a[now],op=1;
			lst=now,now=fa[now];
		}
		int p=pos[minx];b[p]=1;
		if(op==-1){
			if(i*2<=n)vis[i*2]=0;
			if(i*2+1<=n)vis[i*2+1]=0;
		}
		else if(op==0){
			if(p==i*2)vis[i*2]=1,vis[i*2+1]=0;
			else vis[i*2+1]=1;
		}
		else if(op==1){
			now=fa[i],lst=i;
			while(now!=fa[p]){
				if(lst&1)vis[lst^1]=0,vis[lst]=1;else vis[lst]=1;
				lst=now,now=fa[now];
			}
			if(i*2<=n)vis[i*2]=0;
			if(i*2+1<=n)vis[i*2+1]=0;
		}
		else{
			now=fa[i],lst=i;
			while(now!=fa[fa[p]]){
				if(now==fa[p])vis[lst]=vis[lst^1]=1;
				else{if(lst&1)vis[lst^1]=0,vis[lst]=1;else vis[lst]=1;}
				lst=now,now=fa[now];
			}
			if(i*2<=n)vis[i*2]=0;
			if(i*2+1<=n)vis[i*2+1]=0;
		}
		cout<<minx<<" ";
	}
	return 0;
}
```
