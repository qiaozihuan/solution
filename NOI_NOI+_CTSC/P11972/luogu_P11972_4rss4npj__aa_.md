# 思路


我们定义有效点为 $(1,1)$ 能走到它，它也能走到 $(n,m)$ 这个终点。无效点则相反，障碍物一定是无效点。

考虑维护有效点在加上障碍物后是否存在，如果不存在那这个图就完蛋了。

我们考虑加上障碍物，如下图。

![](https://cdn.luogu.com.cn/upload/image_hosting/rrizkhml.png?x-oss-process=image/resize,m_lfit,h_170,w_225)

图中的黑点为原来的无效点，绿点为新加的无效点，不难发现图中的黄点也会跟着变成无效点，因为一个点只会从有效点变成无效一次，所以我们就可以暴力搜索更新无效点。

那问题来了，我们该如何快速判断加上障碍物后是否存在有效点呢？如果我们直接暴力更新判断复杂度是无法接受的。

我们观察没有障碍的情况下每一步都会走到哪里，如下图。
![](https://cdn.luogu.com.cn/upload/image_hosting/hceqfdiv.png)

我们每一步能走到的位置是这样的很多条斜线，显然一个坐标为 $(x,y)$ 的点会在第 $x+y-2$ 步被走到。

判断能否加一个障碍物，发现如果一条斜线上只有它一个有效点，那么这个添加就是不靠谱的，我们对每条斜线记录一下有效点数量就行了，证明不难。

:::info[证明]
如果当前这条斜线存在其他有效点，那么根据有效点的定义就一定存在经过那个有效点的合法路径，所以只用判断在当前斜线是不是唯一的合法点。
:::
:::info[code]
代码很简单，细节也不多。
```cpp
#include<bits/stdc++.h>
#define int long long 
//#pragma GCC optimize("Ofast,unroll-loops")
//#pragma GCC target("avx2,bmi,bmi2,lzcnt,popcnt")

#define pii pair<int,int >

using namespace std;
constexpr int N=1e3+5,W=1e7,B=3167,lgw=25,M=45,INF=1e9,TOT=664595,mod=1e9+7;
int n,m,q,cnt[2*N];
bitset<N>flg[N];
void update(int x,int y){
	if(flg[x-1][y+1]==1){
		if(flg[x-1][y]==0){
			flg[x-1][y]=1;
			cnt[x-1+y]--;
			update(x-1,y);
		}
		if(flg[x][y+1]==0){
			flg[x][y+1]=1;
			cnt[x+y+1]--;
			update(x,y+1);
		}
	}
	if(flg[x+1][y-1]==1){
		if(flg[x][y-1]==0){
			flg[x][y-1]=1;
			cnt[x+y-1]--;
			update(x,y-1);
		}
		if(flg[x+1][y]==0){
			flg[x+1][y]=1;
			cnt[x+y+1]--;
			update(x+1,y);
		}
	}
}
void sol(){
	cin>>n>>m;
	for(int i=0;i<=n;++i)flg[i][0]=flg[i][m+1]=1;
	for(int i=0;i<=m;++i)flg[0][i]=flg[n+1][i]=1;
	for(int i=1;i<=n;++i){
		for(int j=1;j<=m;++j){
			int x;
			cin>>x;
			flg[i][j]=x;
			cnt[i+j]+=(!flg[i][j]);
		}
	}
	for(int i=1;i<=n;++i)for(int j=1;j<=m;++j)if(flg[i][j])update(i,j);

	cin>>q;
	while(q--){
		int x,y;
		cin>>x>>y;
		if(flg[x][y]==0&&cnt[x+y]==1)cout<<0<<'\n';
		else{
			cout<<1<<'\n';
			if(flg[x][y]==0){
				cnt[x+y]--;
				flg[x][y]=1;
				update(x,y);
			}
		}
	}
}

signed main(){
	//freopen("furniture.in","r",stdin);
	//freopen("furniture.out","w",stdout);
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	int t=1;
	//cin>>t;
	while(t--){
		sol();
	}
	return 0;
}
```

:::
