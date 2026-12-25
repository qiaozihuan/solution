先来思考 $m=1$ 如何实现：

先模拟一下 $c$ 较小的时候的分布：
|c=1|c=2|c=3|c=4|c=5|
|:-:|:-:|:-:|:---:|:---:|
|1|101|111|11011|11111|

然后就会发现，当 $c$ 为奇数时，是以 $x$ 的位置（包含），向左和右分别延伸 $\frac{c-1}{2}$ 个；当 $c$ 为偶数时，则是以 $x$ 的位置（不包含），向左和右分别延伸 $\frac{c}{2}$ 个。

然后就解决了这档部分分。

在解决这档部分分的同时，我们还能发现两个性质：

- 一的个数等于 $c$ （无论如何变化，数的总个数不变）。
- 坐标之和不变。


接着回归正题。发现满分与部分分的差别就在于满分的情况可能会产生一连串的合并（如样例）。发现两段合并后还是一串 $1$ ，或是一串 $1$ 中间夹着一个 $0$ 。合并用栈来维护即可。问题在于如何找到一串 $1$ 当中 $0$ 的位置。

我们先假定有这样一个序列：

![](https://cdn.luogu.com.cn/upload/image_hosting/btd5m281.png?x-oss-process=image/resize,m_lfit,h_170,w_225)

坐标之和为 $15$ 。
考虑坐标之和为 $16$ 时：

![](https://cdn.luogu.com.cn/upload/image_hosting/y9x1xjzh.png?x-oss-process=image/resize,m_lfit,h_170,w_225)

为$17$:

![](https://cdn.luogu.com.cn/upload/image_hosting/yfrl45k7.png?x-oss-process=image/resize,m_lfit,h_170,w_225)

以此类推，当和为 $20$ 时，就相当于在和为 $15$ 的基础上，集体右移了一位。

则这个就好算了， $0$ 的位置就看坐标和与基准值（就像上面的 $20$ 和基准值 $15$ ）取模长度的结果。这样还能顺便求出第一个 $1$ 的位置。

实际算的时候注意会出现坐标小于 $0$ 的情况，所以基准值不能像上图一样以 $0$ 开始，可以从负无穷开始。

代码：
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
inline int read(){ //千万不要一边关流一边快读！！！
	int ret=0;
	char c=getchar();
	while(c<'0' || c>'9'){
		c=getchar();
	}
	while(c>='0' && c<='9'){
		ret=ret*10+c-'0';
		c=getchar();
	}
	return ret;
}
int n,q;
int a[2000005];
int c[2000005];
struct lis{
	int beg;
	int z;
	int len;
	int sum;
};
lis sta[2000005];
int tp;
int inf=-2e9;
inline lis merge(lis a,lis b){
	lis ret;
	ret.len =a.len +b.len ;
	ret.sum =a.sum +b.sum ;
	int std=ret.len *inf+(1+ret.len )*ret.len /2;
	ret.beg =inf+1+(ret.sum -std)/ret.len ;
	if((ret.sum -std)%ret.len ==0){
		ret.z =inf;
	}else{
		ret.z =ret.beg +ret.len -(ret.sum -std)%ret.len ;
	}
	return ret;
}
inline void init(){
	for(int i=1;i<=n;i++){
		lis now;
		now.len =c[i];
		int val=c[i]*a[i];
		int std=now.len *inf+(1+now.len )*now.len /2;
		now.beg =inf+1+(val-std)/now.len ;
		if((val-std)%now.len ==0){
			now.z =inf;
		}else{
			now.z =now.beg +now.len -(val-std)%now.len ;
		}
		now.sum =val;
		while(tp>=1){
			lis ttp=sta[tp];
			tp--;
			if((ttp.beg +ttp.len-1 +(ttp.z !=inf))>=now.beg ){
				now=merge(now,ttp);
			}else{
				tp++;
				break;
			}
		}
		sta[++tp]=now;
	}
	return ;
}
int si=0,id=0;
signed main(){
	n=read();
	for(int i=1;i<=n;i++){
		a[i]=read();
		c[i]=read();
	}
	init();
	q=read();
	for(int i=1;i<=q;i++){
		int k=read();
		while((sta[id].len +si)<k){
			si+=sta[id].len ;
			id++;
		}
		lis now=sta[id];
		if(now.z ==inf){
			printf("%lld\n",now.beg +k-si-1);
		}else if(k<=(si+now.z -now.beg )){
			printf("%lld\n",now.beg +k-si-1);
		}else{
			printf("%lld\n",now.z +k-(si+now.z -now.beg ));
		}
	}
	return 0;
}
```
