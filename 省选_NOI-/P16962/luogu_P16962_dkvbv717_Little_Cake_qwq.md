场上性质推完了，结果因为时间复杂度搞错了否掉正解。~~都怪 @[ev_____](/user/751367)~~。

以下所有 $a_i$ 指 $\frac{a_i}{\gcd(a_1,\cdots,a_n)}$。

手玩样例，观察出重排的构造为（没错这个性质真的是我观察出来的）：
$$[x_1p_1,x_2p_1,\cdots,x_ip_1,(s),y_1p_2,y_2p_2,\cdots,y_jp_2]$$
其中 $x_1,x_2,\cdots,x_i$ 互质，$y_1,y_2,\cdots,y_j$ 互质，$p_1,p_2$ 为质数，$(s)$ 表示这个数可有可无，且无法被构造成 $xp_1$ 或 $yp_2$ 的形式。

我们知道了这个构造，那么如何判断呢。

1. 先枚举 $a_1$ 的质因子作为 $p_1$ 标记出第一轮；没标记出来的我们设为数组 $b$，那么枚举 $b_1$ 的质因子作为 $p_2$ 标记出第二轮，若不行就枚举 $b_2$ 的质因子作为 $p_2$。
2. 如果还是不行，就枚举 $a_2$ 的质因子作为 $p_1$ 重复操作。如果 $a_2$ 也不行，那么就输出 `No`。

为啥只需要枚举两个呢？因为 $s$ 不超过一个，所以 $a_1,a_2$ （或 $b_1,b_2$）中一定有一个不是，因此可以这么枚举。

时间复杂度分析：由于一个数 $x$ 的质因子数量是严格小于 $\log x$ 的，所以时间复杂度为 $O(\sqrt{V}+\log V(\sqrt{V}+n\log V))$。 

如果还有不懂看代码吧。
:::success[AC code]
```cpp
const int N=2e5+8;
int n;
int a[N];
int b[N];
void solve()
{
	n=read();
	rep(i,1,n) a[i]=read();
	int gcd=a[1];
	rep(i,1,n) gcd=__gcd(gcd,a[i]);
	int cnt=0;
	rep(i,1,n) {
		a[i]/=gcd;
		if(a[i]==1) cnt++;
	}
	if(cnt>=2) {
		puts("No");
		return ;
	}
	rep(pos1,1,2) {
		int num1=a[pos1];
		rep(x,2,sqrt(num1)) //枚举前两个数的质因子
			if(num1%x==0) {
				while(num1%x==0) num1/=x;
				int len=0;//第一轮没有被标记的个数
				rep(i,1,n)	
					if(a[i]%x) b[++len]=a[i];//没被标记的存入b中
				if(len<=1) {//第一轮就标记完了
					puts("Yes");
					return ;
				}
				rep(pos2,1,2) { 
					int num2=b[pos2];
					rep(y,2,sqrt(num2)) 
						if(num2%y==0) {//枚举未被标记的前两个数的质因子
							while(num2%y==0) num2/=y;
							int qwq=0;//枚举第二轮可以统计多少个数
							rep(j,1,len)
								if(b[j]%y==0) qwq++;
							if(qwq>=len-1) {//判断
								puts("Yes");
								return ;
							}
						}
					if(num2>1) {
						int y=num2;
						int qwq=0;
						rep(j,1,len)
						if(b[j]%y==0) qwq++;
						if(qwq>=len-1) {
							puts("Yes");
							return ;
						}
					}
				}
			}
		if(num1>1) {//CV即可
			int x=num1;
			int len=0;
			rep(i,1,n)	
				if(a[i]%x) b[++len]=a[i];
			if(len<=1) {
				puts("Yes");
				return ;
			}
			rep(pos2,1,2) { 
				int num2=b[pos2];
				rep(y,2,sqrt(num2)) 
				if(num2%y==0) {
					while(num2%y==0) num2/=y;
					int qwq=0;
					rep(j,1,len)
						if(b[j]%y==0) qwq++;
					if(qwq>=len-1) {
						puts("Yes");
						return ;
					}
				}
				if(num2>1) {
					int y=num2;
					int qwq=0;
					rep(j,1,len)
						if(b[j]%y==0) qwq++;
					if(qwq>=len-1) {
						puts("Yes");
						return ;
					}
				}
			}
		}
	}
	puts("No");
}
```
:::
