这个题我曾经看过，没做，然后考试考到了，就趋势了。

对于前 $k$ 优问题，我们一般需要估计函数做优先队列 bfs 对吧。考虑估价函数的设计，需要考虑后面的物品的最优性，所以不妨设 $f_{i,j}$ 表示选择 $[i+1,n]$ 内的物品，在此之前已经选择了 $j$ 个，问可达的最优代价。

转移也很显然，继承前缀状态或者在可行的状态下加入第 $i+1$ 个物品。这个 dp 显然是 $O(nk)$ 的。

当 $k=1$ 时，答案显然是 $f_{1,0}$。但没必要考虑这个东西，我们考虑从初始状态 $(0,0)$ 跑搜索，枚举一个物品 $i$ 选或者不选，如果选，我们就可以通过 dp 数组计算最优代价。也就是说只需要维护能够扩展的，最优秀的一个解，每次取前 $k$ 优即可。

时间复杂度 $O(nk \log n)$ 足以通过。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=2e3+5;
struct Point{
	int x,y;
	bool operator<(const Point &now)const{
		if(now.y==y)return x<now.x;
		return y<now.y;
	}
}a[N];
struct Point1{
	int cnt,val;
	bool operator<(const Point1 &x)const{
		if(x.cnt==cnt)return val<x.val;
		return cnt>x.cnt;
	}Point1 operator+(const Point1 &x)const{
		return (Point1){cnt+x.cnt,val+x.val};
	}
}f[N][N];
vector <Point1> dp,now; 
int n,K,lq;
bool cmp(const Point1 &x,const Point1 &y){
	return x+f[lq][x.cnt]<y+f[lq][y.cnt];
}
signed main(){
//	ios::sync_with_stdio(0);
//	cin.tie(0),cout.tie(0);
	cin >> n >> K;
	for(int i = 1;i <= n;i++)cin >> a[i].x >> a[i].y;
	sort(a+1,a+1+n);
	for(int i = n-1;i >= 1;i--){
		for(int j = 0;j <= i;j++){
			f[i][j]=f[i+1][j];
			if(a[i+1].y>j)f[i][j]=min(f[i][j],f[i+1][j+1]+(Point1){1,a[i+1].x});
		}
	}
	dp.push_back((Point1){0,0});
	for(int i = 0;i <= n;i++){lq=i;
		sort(dp.begin(),dp.end(),cmp);
		if(dp.size()>K)dp.resize(K);
		if(n==i)break;
		now.clear();
		for(auto it:dp){
			int num=it.cnt;
			now.push_back(it);
			if(a[i+1].y>num)now.push_back((Point1){it.cnt+1,it.val+a[i+1].x});
		}dp=now;
	}
	for(int i = 0;i < K;i++)cout << dp[i].cnt << " " << dp[i].val << "\n";
	return 0;
}

```
