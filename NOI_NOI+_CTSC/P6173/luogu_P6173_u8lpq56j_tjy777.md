::::error[声明]
由于本蒟蒻第一次写题解，使用 GPT 修缮了部分 markdown 使用问题，保证本人的贡献大于 GPT。
::::

没什么思路，考虑 DP。

设 $f_{i,j}$ 表示当前处理到第 $i$ 个位置，并且在这里开门，一共打开了 $j$ 扇门时的最小距离。那么容易得到转移：

$$
f_{i,j}=\min_{k<i}\left\{
f_{k,j-1}+\sum\limits_{c=k}^{i-1}a_c\times(c-k)
\right\}
$$

$$
f_{i,j}=\min_{k<i}\left\{
f_{k,j-1}+\sum\limits_{c=k}^{i-1}a_c\times c
-\sum\limits_{c=k}^{i-1}a_c\times k
\right\}
$$

令：

$$
sum_i=\sum\limits_{c=1}^{i}a_c,\qquad
mul_i=\sum\limits_{c=1}^{i}a_c\times c
$$

代入可得：

$$
f_{i,j}=\min_{k<i}\left\{
f_{k,j-1}
+(mul_{i-1}-mul_{k-1})
-k\times(sum_{i-1}-sum_{k-1})
\right\}
$$

整理一下：

$$
f_{i,j}=mul_{i-1}+\min_{k<i}\left\{
f_{k,j-1}-mul_{k-1}
-k\times sum_{i-1}
+k\times sum_{k-1}
\right\}
$$

这个式子考虑斜率优化。

先令：

$$
Y_k=f_{k,j-1}-mul_{k-1}+k\times sum_{k-1}
$$

那么：

$$
f_{i,j}=mul_{i-1}+\min_{k<i}
\left\{Y_k-k\times sum_{i-1}\right\}
$$

然后考虑两个决策点 $k_1$ 和 $k_2$，$k_1$ 优于 $k_2$ 的条件是：

$$
Y_{k_1}-k_1\times sum_{i-1}
<
Y_{k_2}-k_2\times sum_{i-1}
$$

稍微化简可得：

$$
\frac{Y_{k_1}-Y_{k_2}}{k_1-k_2}>sum_{i-1}
$$

（这里钦定 $k_1<k_2$，所以除以 $k_1-k_2$ 时不等号需要反向。）

然后就是把每个决策点看成 $(k,Y_k)$，使用单调队列维护凸包即可。

外层枚举断点 $O(n)$，每次 DP 是 $O(nk)$ 的，所以总时间复杂度为：

$$
\boxed{O(n^2k)}
$$

具体实现可以看代码。（本题是环，要先断环成链，枚举断点作为起点）。

::::success[代码]

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=2005,INF=1e18;
int n,k,a[N],ans=INF;
int sum[N],mul[N];
int q[N],hd,tl;
int f[N][10],y[N];
inline double slope(int k1,int k2){
	double Y=y[k1]-y[k2];
	if(k1==k2) return -1e18;
	return Y/(double)(k1-k2);
}
inline int solve(int st){
	int ed=st+n;
	for(int i=st;i<=ed;i++){
		for(int j=0;j<=k;j++){
			f[i][j]=INF;
		}
	}
	f[st][0]=0;
	for(int j=1;j<=k;j++){
		hd=1;tl=0;
		for(int i=st+1;i<=ed;i++){
			int p=i-1;
			if(f[p][j-1]!=INF){
				y[p]=f[p][j-1]-mul[p-1]+p*sum[p-1];
				while(hd<tl&&slope(q[tl-1],q[tl])>=slope(q[tl],p)) tl--;
				q[++tl]=p;
			}
			while(hd<tl&&slope(q[hd],q[hd+1])<=sum[i-1]) hd++;//此处建议加强数据，刚开始写成sum[i]了都能AC
			if(hd<=tl) f[i][j]=f[q[hd]][j-1]+mul[i-1]-mul[q[hd]-1]-q[hd]*(sum[i-1]-sum[q[hd]-1]);//这里的mul和sum刚开始也没有-1
		}
	}
	return f[ed][k];
}
signed main(){
	n=read();k=read();
	for(int i=1;i<=n;i++){
		a[i]=read();
	}
	for(int i=1;i<=n;i++){
		a[i+n]=a[i];
	}
	for(int i=1;i<=(n<<1);i++){
		sum[i]=sum[i-1]+a[i];
		mul[i]=mul[i-1]+a[i]*i;
	}
	for(int i=1;i<=n;i++){
		ans=min(ans,solve(i));
	}
	write(ans);
	flush();
	return 0;
}
```
::::warning[fastIO部分]
```cpp
namespace fastIO{
	const int IN_BUF=1<<20;
	char inbuf[IN_BUF],*p1=inbuf,*p2=inbuf;
	inline int gc(){
		if(p1==p2){
			p2=(p1=inbuf)+fread(inbuf,1,IN_BUF,stdin);
			if(p1==p2) return EOF;
		}
		return *p1++;
	}
	inline int read(){
		int k=0,f=1;
		int c=gc();
		while(c!=EOF&&!isdigit(c)){
			if(c=='-') f=-1;
			c=gc();
		}
		if(c==EOF) return 0;
		while(isdigit(c)){
			k=(k<<1)+(k<<3)+(c^48);
			c=gc();
		}
		return k*f;
	}
	const int OUT_BUF=1<<22;
	char outbuf[OUT_BUF],*now=outbuf;
	inline void pc(char c){
		if(now-outbuf==OUT_BUF){
			fwrite(outbuf,1,OUT_BUF,stdout);
			now=outbuf;
		}
		*now++=c;
	}
	inline void write(int x){
		if(x==0){
			pc('0');
			return ;
		}
		if(x<0){
			pc('-');
			x=-x;
		}
		char s[25];
		int len=0;
		while(x){
			s[len++]=x%10+'0';
			x/=10;
		}
		while(len--) pc(s[len]);
	}
	inline void readstr(char *s){
		int c=gc();
		while(c!=EOF&&isspace(c)) c=gc();
		while(c!=EOF&&!isspace(c)){
			*s++=(char)c;
			c=gc();
		}
	}
	inline void writestr(const char *s){
		while(*s) pc(*s++);
	}
	inline void flush(){
		fwrite(outbuf,1,now-outbuf,stdout);
		now=outbuf;
	}
}
using namespace fastIO;
```
::::

点个赞再走呗（不想点赞关注也行）。
