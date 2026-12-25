我们先把图按以下方式涂色。

![](https://cdn.luogu.com.cn/upload/image_hosting/pguvr6un.png)

我们发现马只可以从一个涂色的点跳到一个没涂色的点或者送没涂色的点跳到涂色的点，这是一个二分图。

于是问题就转换为了在二分图中，最多选出几个节点，使得他们之间没有边。即为求二分图的最大独立集。

而最大独立集等于节点数减去最小顶点覆盖，而最小顶点覆盖等于最大匹配。所以答案就等于节点数减去最大匹配。

代码如下：


```
#include<bits/stdc++.h>
using namespace std;
int n, m, T;
pair<int, int> match[110][110];
int res, g[110][110];
bool st[110][110];
int dx[10] = {1, -1, 2, -2, 1, -1, 2, -2};
int dy[10] = {2, 2, 1, 1, -2, -2, -1, -1};
bool find(pair<int, int> x){//匈牙利求最大匹配
	for(int i = 0; i < 8; i++){
        int a = x.first + dx[i];
        int b = x.second + dy[i];
        if(a < 1 || a > n || b < 1 || b > m || g[a][b] || st[a][b]) continue;
        st[a][b] = true;
        if(match[a][b].first == 0 || find(match[a][b])){
            match[a][b] = x;
            return true;
        }
	}
	return false;
}
int main(){
	scanf("%d%d%d", &n, &m, &T);
	for(int i = 1; i <= T; i++){
		int x, y;
		scanf("%d%d", &x, &y);
        g[x][y] = 1;
	}
	for(int i = 1; i <= n; i++){
        for(int j = 1; j <= m; j++){
            if(!g[i][j] && (i + j) % 2 == 0){//枚举涂色的点
		        memset(st, 0, sizeof(st));
		        if(find({i, j})) res++;
            }
        }
	}
	printf("%d", n * m - res - T);//记住减去禁止放置的节点数
	return 0;
}
```
