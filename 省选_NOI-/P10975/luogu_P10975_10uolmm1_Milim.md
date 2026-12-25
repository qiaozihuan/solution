## 题意
求一个 $n\times m$ 的矩形由 $1\times 2$ 大小的矩形填满的方案数。
## 思路
首先，很容易想到这种题目是状态压缩动态规划，于是就来思考怎么压。

接着，我们可以将状态压位 $2$ 进制，$0$ 表示当前位置不放到下一行，$1$ 表示当前位置会放到下一行。（如下图）

![](https://cdn.luogu.com.cn/upload/image_hosting/nzq4q3bk.png)

然后，我们发现，当前行是否合法，当前这一行按位或上上一行的二进制中，$0$ 的连通块，每块的长度都为偶数时合法，那么每次在更新时扫一遍判断一下就好了。

再让后，来看状态：$f_{i,c_j}$ 表示枚举到第 $i$ 行，当前状态为第 $j$ 种合法方案时的方案数。这样转移很自然的就出来了：$f_{i,j}=\sum_{k = 1}^{cnt}f_{i,c_k}$，此时，$c_k$ 表示合法的第 $k$ 种状态。那么代码就很好想了

最后，在初始化第 $1$ 行时，只用考虑 $j$ 是否合法，不用枚举上一行去判断，以及输出只用输出 $f_{n,c_1}$（$c_1$ 固定为 $(000...0)_2$）。
## code
```c++14
#include<bits/stdc++.h>
#define int long long
using namespace std;
inline int read(){
	char c=getchar();
	int ret=0,f=1;
	while(c<'0'||c>'9'){
		if(c=='-')f=-1;
		c=getchar();
	}
	while(c>='0'&&c<='9'){
		ret=(ret<<3)+(ret<<1)+c-'0';
		c=getchar();
	}return ret*f;
}
inline void write(int x,int op){
	if(x<0)putchar('-'),x=-x;
	if(x>9)write(x/10,0);
	putchar((char)(x%10+'0'));
	if(op){
		if(op>0)puts("");
		if(op<0)putchar(' ');
		if(op==0)puts("114514");
	}
}
const int N=15,M=1<<15;
int n=read();
int m=read();
int f[N][M];
bool check(int x){//判断
	int cnt=0;
	while(x){
		int t=x&1;
		if(t){
			if(cnt&1)return 0;
			else cnt=0;
		}
		else cnt++;
		x>>=1;
	}return 1;
}
void solve(){
	memset(f,0,sizeof f);//初始化
	int tmp=1<<m;
	for(int i=0;i<tmp;i++)if(check(i|tmp))f[1][i]=1;//第1行的初始化
	for(int i=2;i<=n;i++){
		for(int j=0;j<tmp;j++){
			for(int k=0;k<tmp;k++){
				if((j&k)||!check((j|k)|tmp))continue;//不合法，跳过
				f[i][k]+=f[i-1][j];//转移
			}
		}
	}
	write(f[n][0],1);//输出
	return ;
}
signed main(){
	while(n!=0||m!=0){//多组数据
		solve();
		n=read(),m=read(); 
	}
	return 0;
}//~*完结撒花*~
```
