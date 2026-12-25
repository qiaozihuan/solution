这道题是我在 NOIP 集训时遇到的，出到了 T2，T4 **弱化版**为 [P8518 [IOI 2021] 分糖果](https://www.luogu.com.cn/problem/P8518)。

以下是赛时数据范围：

对所有数据，$2 \le n \le 10^5 , 1 \le q \le 10^5 , 1 \le m \le 5 , 1 \le x,y \le n , x \ne y$

| 测试点 | 特殊限制 |
| :---: | :---: |
| $1 \sim 4$ | $n,q \le 300$ |
| $5 \sim 8$ | $n,q \le 2000$ |
| $9 \sim 10$ | 保证答案 $\le 2$ 或答案为 $-1$ |
| $11 \sim 12$ | 保证答案 $\le 10$ 或答案为 $-1$ |
| $13 \sim 15$ | $m=2$ |
| $16 \sim 20$ | 无特殊限制 |

---

注意，下面写的 20pts 和 40pts 是基于上面这个数据范围的（**与本题无关**），只是赛场上的情况。

# 20pts

首先拿到题面，我的第一反应是 Floyd，通过在每场比赛中暴力建边，用 Floyd 预处理即可。复杂度 $O(n^2m+n^3+q)$。

## Code

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int maxn = 1e5+7;
int n,m,q,dis[303][303],a[5][maxn];
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin >> n >> m;
	for(int i = 0;i<m;i++){
		for(int j = 1;j<=n;j++)cin >> a[i][j];
	}
	if(n<=300){
		memset(dis,0x3f,sizeof dis);
		for(int i = 0;i<m;i++){
			for(int j = 1;j<=n;j++){
				for(int k = j+1;k<=n;k++){
					dis[a[i][j]][a[i][k]]=1;
				}
			}
		}
		for(int k = 1;k<=n;k++){
			for(int j = 1;j<=n;j++){
				if(j==k)continue;
				for(int i = 1;i<=n;i++){
					if(i==j || i==k)continue;
					dis[i][j]=min(dis[i][j],dis[i][k]+dis[k][j]);
				}
			}
		}
	}
	cin >> q;
	while(q--){
		int x,y;
		cin >> x >> y;
		if(dis[x][y]==0x3f3f3f3f)cout << "-1\n";
		else cout << dis[x][y] << "\n";
	}
	return 0;
}
```

笔者在赛时因忘记判断无解情况而爆零，衷心希望读者不要重蹈覆辙。

# 40pts

感觉这个复杂度分配得不是很均匀。

考虑每次询问从 $x$ 出发 bfs 暴搜，每次只找新的可达点。发现每次取出一个点时可达集必为这 $m$ 个排行榜后缀的并，因此得到单次询问复杂度为 $O(nm)$，总复杂度为 $O(nmq)$。

## Code

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int maxn = 1e5+7;
int n,m,q,a[5][maxn],pos[5][maxn],lst[5],f[maxn];
void solve(){
	int x,y;
	cin >> x >> y;
	for(int i = 0;i<m;i++)lst[i]=n;
	for(int i = 1;i<=n;i++)f[i]=0x3f3f3f3f;
	queue<int> q;
	q.push(x);
	f[x]=0;
	while(!q.empty()){
		int sz=q.size();
		while(sz--){
			int u = q.front();q.pop();
			if(u==y){
				cout << f[u] << "\n";
				return;
			}
			for(int i = 0;i<m;i++){
				for(int j = lst[i];j>pos[i][u];j--){
					int v = a[i][j];
					if(f[v]!=0x3f3f3f3f)continue;
					f[v]=f[u]+1;
					q.push(v);
				}
				lst[i]=pos[i][u]-1;
			}
		}
	}
	cout << "-1\n";
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin >> n >> m;
	for(int i = 0;i<m;i++){
		for(int j = 1;j<=n;j++){
			cin >> a[i][j];
			pos[i][a[i][j]]=j;
		}
	}
	cin >> q;
	while(q--)solve();
	return 0;
}
```

# 100pts

考虑令 $f_k(i,a,b)$ 表示花费 $k$ 步，从第 $a$ 行，可达后缀为 $[i,n]$，转移到第 $b$ 行的最长可达后缀。显然我们只要求出这个东西就可以 $O(m^2)$ 地枚举起始行和结尾行回答一个询问了。

但是 $f_k(i,a,b)$ 的复杂度是 $O(n^2m^2)$ 级别。因此考虑倍增。

令 $f_k(i,a,b)$ 表示花费 $2^k$ 步，从第 $a$ 行，可达后缀为 $[i,n]$，转移到第 $b$ 行的最长可达后缀。

显然可以倍增，总时间复杂度为 $O(nm^3logn+qm^2logn)$，即预处理和处理询问的复杂度。

## AC Code

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int maxn = 1e5+7;
int n,m,q,a[5][maxn],pos[5][maxn],f[17][5][5][maxn],nw[5],nw1[5];
void init(){
	for(int x = 0;x<m;x++){
		for(int y = 0;y<m;y++){
			int lw = n+1;
			for(int i = n;i>0;i--){
				lw=min(lw,pos[y][a[x][i]]);
				f[0][x][y][i]=lw;
			}
		} 
	}
	for(int k = 1;k<17;k++){
		for(int x = 0;x<m;x++){
			for(int y = 0;y<m;y++){
				for(int i = n;i>0;i--){
					int lw = n+1;
					for(int z = 0;z<m;z++){
						lw=min(lw,f[k-1][z][y][f[k-1][x][z][i]]);
					}
					f[k][x][y][i]=lw;
				}
			} 
		}
	}
}
int calc(int x,int y){
	if(x==y)return 0;
	int ans = 2;
	for(int i = 0;i<m;i++){
		nw[i]=pos[i][x];
		if(pos[i][x]<pos[i][y])return 1;
	}
	for(int h = 16;h>=0;h--){
		for(int i = 0;i<m;i++)nw1[i]=n+1;
		bool fl = 0;
		for(int i = 0;i<m;i++){
			for(int j = 0;j<m;j++){
				nw1[j]=min(f[h][i][j][nw[i]],nw1[j]);
				if(nw1[j]<=pos[j][y]){
					fl=1;
					break;
				}
			}
			if(fl)break;
		}
		if(!fl){
			for(int i = 0;i<m;i++)nw[i]=nw1[i];
			ans+=(1<<h);
		}
	}
	if(ans>n)return -1;
	return ans;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin >> n >> m;
	for(int i = 0;i<m;i++){
		for(int j = 1;j<=n;j++){
			cin >> a[i][j];
			pos[i][a[i][j]]=j;
		}
	}
	init();
	cin >> q;
	while(q--){
		int x,y;
		cin >> x >> y;
		cout << calc(x,y) << "\n";
	}
	return 0;
}
```

笔者在补题时又因忘记判断无解情况而调了将近一个小时，同样希望读者不要重蹈覆辙。
