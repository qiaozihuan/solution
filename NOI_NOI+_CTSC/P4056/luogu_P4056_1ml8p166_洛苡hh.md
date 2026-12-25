完全不会斜率优化的戳[这里](https://www.cnblogs.com/luoyi-hh/p/18940250)。

第一思路是设 $f_i$ 表示走到第 $i$ 个岛上的最大收益，有转移方程：

$$
f_i = \max_{j,x_j \le x_i,y_j \le y_i} f_j - ((x_i-x_j)^2+ (y_i-y_j)^2) + v_i
$$

注意到方程中有两个 $i,j$ 交乘项，无法直接进行斜率优化，但是不难发现坐标的数据范围很小，我们可以考虑枚举一维坐标将其变为常量，然后再用斜率优化去做另一维，这样复杂度是 $O(nm)$ 的。

但其实我们有复杂度更加优秀的做法，需要观察一些性质。

设 $f_{i,j}$ 表示走到坐标为 $(i,j)$ 的最大收益。

朴素转移方程是 $O(m^4)$ 的，枚举当前坐标，枚举决策点坐标，然后进行转移。

考虑对于同一列上的两个转移点 $j,k$。

![](https://cdn.luogu.com.cn/upload/image_hosting/msth9g13.png)

1号路线的代价为 $(x_i-x_k)^2+(y_i-y_k)^2$。

2号路线的代价为 $(x_j-x_k)^2 + (x_i-x_j)^2+(y_i-y_j)^2$。

由于 $(x_j-x_k)+(x_i-x_j) = x_i-x_k$ 不难发现有2号路线优于1号路线。

即每一列上最优的转移点是行坐标最大的点，于是确定了决策点的列也就确定了行，复杂度优化为 $O(m^3)$。

我们记第 $i$ 列的最优转移点为 $pos_i,i$。

则有转移方程：

$$
f_{i,j} = \max_{k=1}^{j-1} f_{pos_k,k} - ((i-pos_k)^2+(j-k)^2) + v_{i,j}
$$

由于行是固定的，为了方便下文记在第 $i$ 行 $dis_j=(i-pos_j)^2$。

$$
f_{i,j} = \max_{k=1}^{j-1} f_{pos_k,k} - (dis_k^2+(j-k)^2) + v_{i,j} \\
f_{i,j} = v_{i,j} -j^2 + \max_{k=1}^{j-1} 2jk + f_{pos_k,k} - dis_k -k^2
$$

以 $(k,f_{pos_k,k} - dis_k -k^2)$ 为坐标维护上凸壳，用斜率为 $-2j$ 的直线去切，注意到坐标和斜率均单调。

复杂度优化为 $O(m^2)$。

代码：

```cpp
#include<bits/stdc++.h>
#define MAXN 200005
#define MAXM 1005
#define int long long
#define look_memory cerr<<abs(&M2-&M1)/1024.0/1024<<'\n'
#define look_time cerr<<(clock()-Time)*1.0/CLOCKS_PER_SEC<<'\n'
using namespace std;

inline int read(){
    int x=0;
    int f=1;
    char c=getchar();
    while(c<'0' || c>'9'){
        if(c=='-') f=-1;
        c=getchar();
    }
    while(c>='0' && c<='9'){
        x=(x<<1)+(x<<3)+(c^48);
		c=getchar();
	}
	return x*f;
}

bool M1;
int n,m;
struct node{
	int x,y;
};
int w[MAXM][MAXM];
deque<node> q;
int pos[MAXM],dis[MAXM],f[MAXM][MAXM];
const int inf=1e9;
const double eps=1e-6;

double get_k(node aa,node bb){
	return 1.0*(bb.y-aa.y)/((aa.x==bb.x)?eps:(bb.x-aa.x));
}

bool M2;

signed main(){
//  freopen("","r",stdin);
//  freopen("","w",stdout);
    int Time=clock();
	n=read();m=read();
	for(int i=1;i<=n;i++){
		int x,y;
		x=read();y=read();
		w[x][y]=read();
	}
	f[1][1]=w[1][1];
	pos[1]=1;
	for(int i=1;i<=m;i++){
		q.clear();
		for(int j=1;j<=m;j++){
			if(pos[j]) dis[j]=(i-pos[j])*(i-pos[j]);
			else dis[j]=0;
		}
		for(int j=1;j<=m;j++){
			if(pos[j]){
				node tmp={j,f[pos[j]][j]-dis[j]-j*j};
				while(q.size()>=2 && get_k(q[q.size()-2],tmp)>=get_k(q[q.size()-2],q.back())) q.pop_back();
				q.push_back(tmp);
			}
			if(w[i][j] && (i>1||j>1)){
				while(q.size()>=2 && -2*j<=get_k(q[0],q[1])) q.pop_front();
				int x=q.front().x,y=q.front().y;
				f[i][j]=w[i][j]-j*j+2*j*x+y;
				pos[j]=i;
				dis[j]=0;
				node tmp={j,f[pos[j]][j]-dis[j]-j*j};
				while(q.size()>=2 && get_k(q[q.size()-2],tmp)>=get_k(q[q.size()-2],q.back())) q.pop_back();
				q.push_back(tmp);
			}
		}
	}
	int ans=f[m][m];
	printf("%lld\n",ans);
    look_memory;
    look_time;
    return 0;
}
```
