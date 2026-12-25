线性做法。

将每个单词视为从开头字母到结尾字母的有向边建成图，那么游戏过程转化为给定一个至多 $3$ 个点的有向图上进行博弈。

考虑哪些信息是冗余的，假设有两条反边 $i \to j$ 和 $j\to i$ ，若此时在删去这两条边的图中某方是必胜的，那么另一方在原图中一定会在某次操作选择删掉的边，而此时必胜方就可以通过一次撤销操作再次变为必胜态，所以删去这两条边后胜负状态不变。自环也是同理，若一个点有两个自环，那么可以再走一次自环进行撤销。

于是我们把可以这样撤销的自环和双向边两两删掉，也就是删去所有二元环与偶数个自环。因为原图只有三个点，所以此时只有两种情况：

1. 不含有三元环：图是 DAG，每条边最多用一次。
2. 恰为三元环：此时图形如 $1\to 2\to 3\to 1$，所以访问点的顺序是固定的。故对于每一种自环情况，状态数为线性。

这样，如果把自环的 $2^3$ 种情况看做常数，加上剪枝直接搜的复杂度是 $O(n)$ 的。

考虑记 $f_{i,s}$ 表示走了 $i$ 步，自环状态为 $s$ 的胜负情况，转移考虑走自环和走向别的点两种情况分别转移即可，通过滚动数组可以实现常数空间。

但是由于比较难写，所以下面给出线性空间的搜索代码。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;

int read(){
	int s=0,f=1;
	char c=getchar();
	while(c<'0'||c>'9'){
		if(c=='-')f=-1;
		c=getchar();
	}
	while(c>='0'&&c<='9'){
		s=s*10+c-'0';
		c=getchar();
	}
	return s*f;
}

int n;
int a[3][3],b[3][3];
int mp[26];
string s;

int dfs(int u){
	if(b[u][u]){
		b[u][u]--;
		int res=dfs(u);
		b[u][u]++;
		if(!res)return 1;
	}
	for(int v=0;v<3;v++){
		if(v==u||!b[u][v])continue;
		b[u][v]--;
		int res=dfs(v);
		b[u][v]++;
		if(!res)return 1;
	}
	return 0;
}

int check(int st){
	for(int i=0;i<3;i++)b[i][i]&=1;
	for(int i=0;i<3;i++)
		for(int j=i+1;j<3;j++){
			int x=min(b[i][j],b[j][i]);
			b[i][j]-=x,b[j][i]-=x;
		}
	return dfs(st);
}

signed main(){
	n=read();
	int tot=0;
	for(int i=1;i<=n;i++){
		cin>>s;
		int x=s[0]-'a',y=s[s.size()-1]-'a';
		if(!mp[x])mp[x]=++tot;
		if(!mp[y])mp[y]=++tot;
		a[mp[x]-1][mp[y]-1]++;
	}

	int ans=0;
	for(int i=0;i<3;i++)
		for(int j=0;j<3;j++){
			if(!a[i][j])continue;
			for(int x=0;x<3;x++)
				for(int y=0;y<3;y++)
					b[x][y]=a[x][y];
			b[i][j]--;
			if(!check(j))ans+=a[i][j];
		}

	printf("%d\n",ans);
	return 0;
}

```
