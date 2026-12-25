[题目传送门](https://www.luogu.com.cn/problem/P10812)

路径计数问题，考虑用 dp 实现。本题解从 $N$ 到 $1$ dp。先设计一个高复杂度的 dp，再优化。

因为可以向 $i+1$ 走，所以一个状态必须要知道最左边走到了哪里，才能不重复向 $i-1$ 走。

而为了不再次走到右边走过的地方，也要有一维表示右边走过的地方最靠左的坐标。

于是第一版 dp 出炉了。设 $f_{x,y,z}$ 表示当前位置为 $x$，最左边走到过 $y$，右边走过的地方最左边的坐标为 $z$，从 $N$ 走到这个状态的方案数，默认 $y\le x<z$。初始状态 $f_{N,N,N+1}=1$。可以列出转移方程：
$$\begin{equation}f_{x,x,x+1}=\sum\limits_{i=x+2}^{N+1}f_{x+1,x+1,i}\end{equation}$$
即从 $x+1$ 到 $x$。
$$\begin{equation}f_{x,x,z}=\sum\limits_{x|i,i\ge z}\sum\limits_{j=i+1}^{N+1}f_{i,z,j}\end{equation}$$
即从 $x$ 的倍数到 $x$，并且枚举 $x$ 的倍数的最左边到达的位置以及右边走过的地方最靠左的坐标。
$$\begin{equation}f_{x,y,z}=f_{x-1,y,z}\end{equation}$$
即从 $x-1$ 到 $x$，这里 $y>x$，注意枚举 $z$ 的时候 $x<z\le N+1$。

最后答案就是 $\sum\limits_{i=2}^{N+1}f_{1,1,i}$。这样可以过 $N\le 300$ 的测试点。
```cpp
#include<cstdio>
using namespace std;
void rd(){}
template<typename T,typename... U> void rd(T &x,U &...arg){
	x=0;int f=1;char c=getchar();
	while(c<'0'||c>'9'){if(c=='-') f=-1;c=getchar();}
	while(c>='0'&&c<='9') x=x*10+c-48,c=getchar();
	x*=f;rd(arg...);
}
const int maxn=305;
int N,P;
int f[maxn][maxn][maxn];//当前位置 最左到达位置 右边到达过的最靠左的坐标 
int main(){
	rd(N,P);
	f[N][N][N+1]=1;
	for(int y=N-1;y;y--){
		for(int x=y;x<=N;x++){
			if(x==y){
				for(int z=x+2;z<=N+1;z++)//x+1到x 
					(f[x][x][x+1]+=f[x+1][x+1][z])%=P;
				for(int z=x+1;z<=N;z++)//右边到达过的最靠左的坐标 
					for(int i=((z-1)/x+1)*x;i<=N;i+=x)//x的倍数 
						for(int j=i+1;j<=N+1;j++)//i的右边 
							(f[x][x][z]+=f[i][z][j])%=P;
				continue;
			}
			for(int z=x+1;z<=N+1;z++)//x>y 只能从左边向右走 
				f[x][y][z]=f[x-1][y][z]; 
		}
	}
	long long ans=0;
	for(int i=2;i<=N+1;i++) (ans+=f[1][1][i])%=P;
	printf("%lld",ans);
	return 0;
}
```
发现第三维有点多余，造成了很多不必要的状态，考虑怎么通过转移的顺序压缩掉它。

瓶颈在于 $(2)$ 式。观察转移式，发现 $z$ 是共同的下标，并且 $z$ 在式子右边的第二维上。也就是说，状态 $f_{i,z}$ 就已经限制了这个状态可以转移到哪里，那么就可以在求出 $f_{i,z}$ 后直接向 $f_{x,x}$ 转移，即直接向因数转移，这样就不用管 $f_{x,x}$ 的第三维了。

注意到 $(1)$ 式在压掉第三维后可以 $O(1)$ 转移；而 $(2)(3)$ 式转移之后值相同，并且下标连续，差分即可。由于要向因数转移，所以时间复杂度是 $O(N^2logN)$。可能是我常数大，$f$ 数组要开 int 才行。

代码实现中将两维换了一下位置。
```cpp
#include<cstdio>
#include<vector>
using namespace std;
void rd(){}
template<typename T,typename... U> void rd(T &x,U &...arg){
	x=0;int f=1;char c=getchar();
	while(c<'0'||c>'9'){if(c=='-') f=-1;c=getchar();}
	while(c>='0'&&c<='9') x=x*10+c-48,c=getchar();
	x*=f;rd(arg...);
}
const int maxn=5e3+5;
int N,P;
int f[maxn][maxn];//最小到达位置 当前位置
vector<int> vec[maxn];
int main(){
	rd(N,P);
	for(int i=1;i<=N;i++)
		for(int j=i+i;j<=N;j+=i)
			vec[j].push_back(i);
	f[N][N]=1;
	for(int j=N;j;j--){
		for(int i=j;i<=N;i++){
			(f[j][i]+=f[j][i-1])%=P;
			if(i==j) (f[i-1][i-1]+=f[i][i])%=P,(f[i-1][i]+=P-f[i][i])%=P;
			for(auto k:vec[i]){
				if(k>=j) break;
				(f[k][k]+=f[j][i])%=P,(f[k][j]+=P-f[j][i])%=P; 
			}
		}
	}
	printf("%d",f[1][1]);
	return 0;
}
```
