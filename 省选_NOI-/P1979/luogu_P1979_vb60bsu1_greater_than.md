看到楼上的大佬们说 bfs 不能过，但我的广搜能过。
### 思路
对于每一个询问，我们直接开跑搜索，有一点要注意，如果我们搜到的那一个新的空白格的位置 $(x,y)$ 与那个指定棋子的初始位置相同的话，就要做出一些特判即可，809 毫秒 AC。
**注：尽量不要卡常，我越卡越慢**。

### Code and [AC Link](https://www.luogu.com.cn/record/199408728)
```cpp
#include<bits/stdc++.h>
#define N 32
using namespace std;
int n, m, q,g[N][N],dx[]={0,0,1,-1},dy[]={1,-1,0,0};
struct node {int a, bj, c, d, step;};
node qq[N * N * N * N];
int hd, tl;
bool bj[N][N][N][N];
int main(){
	ios::sync_with_stdio(false),cin.tie(nullptr),cout.tie(nullptr);
	cin >> n >> m >> q;
	for(int i = 1; i <= n; i++){
		for(int j = 1; j <= m; j++){
			cin >> g[i][j];
		}
	}
	int a, b, c, d, e, f;
	while(q--){
		memset(bj, 0, sizeof(bj));
		cin >> a >> b >> c >> d >> e >> f;
		hd = 1, tl = 0;
		qq[++tl] = (node){a, b, c, d, 0};
		bj[a][b][c][d] = 1;
		int ans = -1;
		while(hd <= tl){
			node tmp = qq[hd];
			hd++;
			if(tmp.c == e && tmp.d == f){
				ans = tmp.step;
				break;
			}
			for(register int i = 0; i < 4; i++){
				int xx = tmp.a + dx[i], yy = tmp.bj + dy[i];
				if(xx < 1 || xx > n || yy < 1 || yy > m || g[xx][yy] == 0) continue;
				if(xx == tmp.c && yy == tmp.d){
					if(!bj[xx][yy][tmp.a][tmp.bj]){
						qq[++tl] = (node){xx, yy, tmp.a, tmp.bj, tmp.step + 1};
						bj[xx][yy][tmp.a][tmp.bj] = 1;
					} 
				}else{
					if(!bj[xx][yy][tmp.c][tmp.d]){
						qq[++tl] = (node){xx, yy, tmp.c, tmp.d, tmp.step + 1};
						bj[xx][yy][tmp.c][tmp.d] = 1;
					}
				}
			}
		}
		cout << ans << endl;
	}
}
```
