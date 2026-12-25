将每 $\sqrt w$ 个数分成一组，看成 $w\times\sqrt w$ 的 $01$ 矩阵。若可以转置，则可以通过预处理 $[0,2^{\sqrt w})$ 这些数的前缀 $0$ 的个数、后缀 $0$ 的个数和答案（注意判一下全 $0$），做到每 $\sqrt w$ 个数 $O(w)$，即总复杂度 $O(n\sqrt w)$。

关键在于如何转置：$1$ 个 `unsigned long long` 转成 $8$ 个 `uint8_t`，预处理一下 $[0,2^w)$ 这些数的第 $i$ 个二进制位转成一个所对应第 $\sqrt w i+t$ 个二进制位（$0\le t<\sqrt w$）的 `unsigned long long` 后很容易得到。这部分每 $\sqrt w$ 个数也是 $O(w)$，最终总复杂度为 $O(n\sqrt w)$。

但我真不知道为啥它只能掐着点过：

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ull unsigned long long 
namespace READ{
	inline ull Read(){
		char ch=getchar();
		ull s=0;
		while(ch<'0'||ch>'9') ch=getchar();
		while(ch>='0'&&ch<='9') s=(s<<1)+(s<<3)+(ch^'0'),ch=getchar();
		return s;
	}
	ull tp[10005];int l,r;ull g1,g2;
	inline void init(int &n){
		int i,k;
		n=Read(),k=Read(),l=1;
		for(i=1;i<=k;i++)tp[i]=Read();
	}
	inline ull read(){
		if(l>r)
			l=Read(),r=Read(),g1=Read(),g2=Read();
		return tp[l++]*g1+g2;
	}
}
static unsigned long long w[8][256];
static uint8_t l[256],r[256],t[256];
int nowr[64],n;
ull a[8],c[8],ans[64],sum;
#define work1(k,h) c[0]|=w[k][x[h  ]],c[1]|=w[k][x[h+1]],c[2]|=w[k][x[h+2]],c[3]|=w[k][x[h+3]],\
				   c[4]|=w[k][x[h+4]],c[5]|=w[k][x[h+5]],c[6]|=w[k][x[h+6]],c[7]|=w[k][x[h+7]]
#define c2(i) (!x[i])?(ans[i]+=(nowr[i]<<3)+36,nowr[i]+=8):\
(ans[i]+=t[x[i]]+((((nowr[i]<<1)+1+l[x[i]])*l[x[i]])>>1),nowr[i]=r[x[i]])
signed main(){
	for(int i=1;i<256;++i){
		r[i]=__builtin_clz((unsigned int)(i)<<24),l[i]=__builtin_ctz(i);
		int now=0;
		for(int k=l[i],cnt=0;k<8;++k)((i>>k)&1)?(cnt=0):(now+=++cnt);
		t[i]=now;
	}
	for(int k=0;k<8;++k){
		union{unsigned long long t;uint8_t c[8];}x;x.t=0;
		for(int i=1,now;i<256;++i){
			now=__builtin_ctz(i);
			for(int j=0;j<now;++j)x.c[j]=0;
			x.c[now]=1<<k;w[k][i]=x.t;
		}
	}READ::init(n);
	for(int i=8;i<=n;i+=8){
		a[0]=READ::read(),a[1]=READ::read(),a[2]=READ::read(),a[3]=READ::read(),
		a[4]=READ::read(),a[5]=READ::read(),a[6]=READ::read(),a[7]=READ::read();
		uint8_t*x=(uint8_t*)(a);
		c[0]=c[1]=c[2]=c[3]=c[4]=c[5]=c[6]=c[7]=0;
		work1(0,0),work1(1,8),work1(2,16),work1(3,24),work1(4,32),work1(5,40),work1(6,48),work1(7,56);
		x=(uint8_t*)(c);
		c2(0),c2(1),c2(2),c2(3),c2(4),c2(5),c2(6),c2(7),c2(8),c2(9),c2(10),c2(11),c2(12),c2(13),
		c2(14),c2(15),c2(16),c2(17),c2(18),c2(19),c2(20),c2(21),c2(22),c2(23),c2(24),c2(25),c2(26),
		c2(27),c2(28),c2(29),c2(30),c2(31),c2(32),c2(33),c2(34),c2(35),c2(36),c2(37),c2(38),c2(39),
		c2(40),c2(41),c2(42),c2(43),c2(44),c2(45),c2(46),c2(47),c2(48),c2(49),c2(50),c2(51),c2(52),
		c2(53),c2(54),c2(55),c2(56),c2(57),c2(58),c2(59),c2(60),c2(61),c2(62),c2(63);
	}
	for(int i=n&7;i--;){
		unsigned long long x;x=READ::read();
		for(int j=0;j<64;++j)((x>>j)&1)?(nowr[j]=0):(ans[j]+=++nowr[j]);
	}
	for(int j=0;j<64;++j)ans[j]=(n*(long long)(n+1)/2)-ans[j];
	for(int j=0;j<64;++j)sum+=(ans[j]<<j);
	cout<<sum;
	return 0;
}
```
