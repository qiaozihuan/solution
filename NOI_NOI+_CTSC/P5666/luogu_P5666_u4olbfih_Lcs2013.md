$7$ 月 $25$ 日：修改了一处笔误（管理员求过）。

这什么神秘题目，调了我 $3$ 个小时。

思路，这道题要求我们把一棵树分成两颗树分别找重心，一颗树中 $O(n)$ 找每颗子树重心都会吧，不会的去 [求重心模板](https://www.luogu.com.cn/problem/CF685B) 看一看。

我们已经预处理了每颗子树的重心，接下来就是重头戏，如何用 $O(\log n)$ 的时间复杂度求出另一颗含原来的根的树的重心了。

这个时候，我们可以发现，新的重心会远离原重心，那我我们就可以想到以重心为根。

分类讨论：    
1. 切出的子树在重儿子中，那么重心就必定会往次重儿子方向移动。
2. 切出的子树不在重儿子中，那么重心就必定会往重儿子方向移动。

那么我们怎么判定切出的子树在不在重儿子内呢？很简单，只需要用 LCA 就可以轻松判断了。

最后我们预处理倍增数组，一直往重儿子跳找中心，就可以求出新中心了。

一些坑点：

1. 十年 OI 一场空，不开 ____ 见祖宗。
2. 一棵树的中心可能有两个。
3. 倍增跳的时候有可能会先跳到后一个重心，记得判定。
4. 检查你有没有算重复。

AC代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,q,x,y,rt,son1[300010][30],son2[300010],son[300010],siz[300010],fa[300010][30],wei[300010],wai[300010],dp[300010],ans,temp,f,t,vis;
vector<int> e[300010];
void find(int u,int f){
	siz[u]=1;
	for(int i:e[u]){
		if(i!=f){
			find(i,u);
			siz[u]+=siz[i];
			if(siz[son[u]]<siz[i]) son[u]=i;
		}
	} 
	if(siz[son[u]]<=n/2&&n-siz[u]<=n/2) rt=u;
}
void dfs1(int u,int f){
	//cout<<"dfs(in): "<<u<<" "<<f<<"\n";
	siz[u]=1;
	wei[u]=u;
	fa[u][0]=f;
	dp[u]=dp[f]+1;
	for(int i:e[u]){
		if(i!=f){
			//cout<<son1[u][0]<<" "<<son2[u]<<" "<<i<<" "<<siz[son1[u][0]]<<" "<<siz[son2[u]]<<" "<<siz[i]<<"\n";
			dfs1(i,u);
			siz[u]+=siz[i];
			if(siz[son1[u][0]]<siz[i]){
				wei[u]=wei[i];
				son2[u]=son1[u][0];
				son1[u][0]=i;
			}
			else if(siz[son2[u]]<siz[i]) son2[u]=i;
		}
	}
	while(siz[u]-siz[wei[u]]>siz[u]/2){
		//cout<<siz[u]<<" "<<wei[u]<<" "<<siz[wei[u]]<<"\n";
		wei[u]=fa[wei[u]][0];
	}
	if(siz[wei[u]]<=siz[u]/2&&wei[u]!=u) wai[u]=fa[wei[u]][0];
	/*
	cout<<"fa[ "<<u<<" ] = "<<f<<"\n";
	cout<<"son1[ "<<u<<" ][ 0 ] = "<<son1[u][0]<<"\n";
	cout<<"son2[ "<<u<<" ] = "<<son2[u]<<"\n";
	cout<<"siz[ "<<u<<" ] = "<<siz[u]<<"\n";
	cout<<"wei[ "<<u<<" ] = "<<wei[u]<<"\n";
	cout<<"wai[ "<<u<<" ] = "<<wai[u]<<"\n";
	cout<<"dfs(out): "<<u<<" "<<f<<"\n";
	*/
}
int LCA(int x,int y){
	if(dp[x]<dp[y]) swap(x,y);
	for(int i=20;i>=0;i--){
		if(dp[fa[x][i]]>=dp[y]){
			x=fa[x][i];
		} 
	}
	if(x==y) return x;
	for(int i=20;i>=0;i--){
		if(fa[x][i]!=fa[y][i]){
			x=fa[x][i];
			y=fa[y][i]; 
		}
	}
	return fa[x][0];
}
signed main(){
	cin>>t;
	while(t--){
		memset(dp,0,sizeof(dp));
		memset(wei,0,sizeof(wei));
		memset(siz,0,sizeof(siz));
		memset(son,0,sizeof(son));
		memset(son1,0,sizeof(son1));
		memset(son2,0,sizeof(son2));
        memset(fa,0,sizeof(fa));
		memset(wai,0,sizeof(wai));
		ans=0;
		cin>>n;
		for(int i=1;i<=n;i++) e[i].clear();
		for(int i=1;i<n;i++){
			cin>>x>>y;
			e[x].push_back(y);
			e[y].push_back(x);
		}
		find(1,0);
		//cout<<rt<<"\n";
		dfs1(rt,0);
		for(int i=1;i<=n+3;i++){
			for(int j=0;j<=20;j++){
				if(son1[i][j]==0) son1[i][j]=n+3;
			}
		}
		for(int j=1;j<=20;j++){
			for(int i=1;i<=n;i++){
				son1[i][j]=son1[son1[i][j-1]][j-1];
			}
		}
		for(int j=1;j<=20;j++){
			for(int i=1;i<=n;i++){
				fa[i][j]=fa[fa[i][j-1]][j-1];
			}
		}
		for(int i=1;i<=n;i++){
			if(i==rt) continue;
			//cout<<i<<" ";
			ans+=wei[i];
			ans+=wai[i];
			temp=rt;
			vis=0;
			f=LCA(son1[rt][0],i);
			if(f==rt){
				if(siz[son1[rt][0]]<=(n-siz[i])/2){
					ans+=temp;
					vis=temp;
				}
				temp=son1[temp][0];
			}
			else{
				if(siz[son1[rt][0]]-siz[i]<=(n-siz[i])/2&&siz[son2[rt]]<=(n-siz[i])/2){
					ans+=temp;
					vis=temp;
				}
				temp=son2[temp];
			}
			//cout<<temp<<" ";
			if(n-siz[temp]-siz[i]<=(n-siz[i])/2&&(siz[son1[temp][0]]<=(n-siz[i])/2)){
				ans+=temp;
				vis=temp;
			} 
			for(int j=20;j>=0;j--){
				int pos=son1[temp][j];
				//cout<<pos<<" ";
				if((n-siz[pos]-siz[i])<=(n-siz[i])/2&&pos!=n+3){
					temp=pos;
					if(siz[son1[temp][0]]<=(n-siz[i])/2){
						ans+=temp;
						if(pos!=n+3&&fa[temp][0]!=vis&&n-siz[fa[temp][0]]-siz[i]<=(n-siz[i])/2&&siz[son1[fa[temp][0]][0]]<=(n-siz[i])/2) ans+=fa[temp][0];
						vis=temp;
						//cout<<"! "<<vis<<" ";
					}
				} 
			}
			//cout<<"ans: "<<ans<<"\n";
		}
		cout<<ans<<"\n";
	}
}
/*
2
10
4 7
5 10
7 8
2 7
2 6
1 6
1 3
3 9
3 10
8
4 7
3 5
3 7
6 8
2 7
1 2
1 8

ans:
115
92
*/
```
