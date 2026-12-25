根据 [P4159](https://www.luogu.com.cn/problem/P4159)，我们套路地对本题转化：

先考虑当边权取值 $0$ 或 $1$ 时，我们设 $dp_{i,j,k}$ 表示从 $i$ 走到 $j$ 花费 $k$ 的代价。容易发现转移是简单的。那么有转移 $dp_{i,j,k}=\sum \limits _{k=1} ^n dp_{i,k,t-1}\times dp_{k+1,j,1}$。进一步地展开，有 $dp_t=dp_1 ^t$。拿个矩阵快速幂可以优化到 $O(\log t)$。

若取值更大，我们考虑拆点。有以下拆点方式：

- 对于满足 $1\le x \le n$，我们让 $(x,w)$ 与 $(x,w-1)$ 连边。

- 对于给定的边 $(x,y,w)$，我们让 $(x,0)$ 与 $(y,w-1)$ 连边。

- 当我们查询 $(x,y)$ 的距离时，我们只能查询 $(x,0)$ 到 $(y,0)$ 的距离。

此时我们将取值更多转换成了取值 $0,1$ 的做法。可自行画图理解。

$k$ 非常大，若按照上面的思路我们是必须要枚举 $k$ 的，复杂度无法接受。但由于我们只需要第 $k$ 长的路径，我们可以考虑倍增跳矩阵乘法。

不妨假设我们的矩阵乘法的矩阵为 $I$，我们可以预处理出 $\forall 1\le i\le \log k,I^i$，然后一个一个的减。用倍增优化后可以把 $O(k)$ 降到 $O(\log k)$。

然后，就是数据类型的选择了。

code:

```cpp

int n,m,k;
#define n_ ((n<<1LL)+n)//n*3
class mat{
	public:
		int a[186][186];
		inline void ini(){
			memset(a,0,sizeof a);
			return;
		}
		inline int *operator[](int x){
			return a[x];
		}
		inline friend mat operator*(mat a,mat b){
			mat c;
			c.ini();
			for(int i=0;i<=n_;i++)
				for(int j=0;j<=n_;j++)
					for(int k=0;k<=n_;k++)
						c[i][j]=(c[i][j]+a[i][k]*b[k][j]);//出题人不给mod一点也不良心/kk
			return c;
		}
		inline void print(){
			for(int i=0;i<=n_;i++,puts(""))
				for(int j=0;j<=n_;j++)
					std::cout<<a[i][j]<<" ";
			return;
		}
}bz[186],qwq;
inline int id(int x,int y){
	return ((x-1)<<1)+y+x-1;
}
int ans;
signed main(){
	std::cin>>n>>m>>k;
	for(int i=1;i<=n;i++)
		qwq[0][id(i,1)]=bz[0][id(i,1)][0]=bz[0][id(i,2)][id(i,1)]=bz[0][id(i,3)][id(i,2)]=1;//取值转换的那一部分
	bz[0][0][0]=1;//其中 bz 为倍增。
	for(int i=1;i<=m;i++){
		int u,v,w;
		std::cin>>u>>v>>w;
		bz[0][id(u,1)][id(v,w)]++;//重边所以要用自增
	}
	int point=0;//倍增
	while(++point){
		bz[point]=bz[point-1]*bz[point-1];
		if((qwq*bz[point])[0][0]-n>=k)//如果当前处理的已经超过 k 则不必要处理下去，解一定可以处理出来
			break;
		if(point>64){//特别的，如果超过 64 就断定它无解
			puts("-1");
			exit(0);
		}
	}
	while(point+1){//从大往小考虑 I^point
		if((qwq*bz[point])[0][0]-n<k){//如果小于则一定是答案的一部分
			qwq=qwq*bz[point];
			ans+=(1LL<<point);
		}
		point--;
	}
	std::cout<<ans;
	return 0;//撒花
}

```
