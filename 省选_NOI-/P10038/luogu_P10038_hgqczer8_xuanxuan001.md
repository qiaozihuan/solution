其实不需要官方题解那么多的讨论。

~~题外话，35pts 是啥做法啊。~~

不难发现阶乘只是诈骗的，因为 $n! > \sum\limits_{i=1}^{n-1}i!$，所以其实就是比较两边的 $\max$。

那么发现所有的原子一定会以最大值为分界，所有非最大值都会向离开最大值的方向走，最大值的方向取决于非最大值相对于它的位置。

然后自然而然地想到在两边放大的值，通过它们的消失让中间小的值反复来回走，然后发现怎么构造都不行。

看到 $n \le 100$ 的限制，想想应该不是什么贪心，所以考虑 dp，发现一开始的原子一定是一个区间，之后分成两个部分的时候这两部分一定会背道而驰直到某一部分彻底地消失掉，因为最大值在分界处，它会永远压着两边不断地离开。

当然有一个例外，就是在次大值离开的时候可能会改变最大值的方向，但感性理解以下这样应该一定不优，因为离开大部队的最大值会不断地压着两边继续分开，这时可能有一边已经消失了但另一边还要继续跑而不能进行下一步分裂。

于是可以直接枚举断开的位置 $k$，然后可以直接求出接下来会演变成什么区间以及需要的时间。

但这时还需要考虑前面对最大值的限制，但发现其实不用考虑，因为有一边在演化后会直接消失，所以把最大值放在消失的这一边就行了，这一边的其他位置用最小的几个值就能保证次大值在另一边，然后输出方案即可。

代码

```
#include<cstdio>
#define TY int
#define MAXN 102
#define debug if( 1 &&putchar('>'))
#define FOR(i,a,b) for(TY i=(a);i<=(b);i=-~i)
#define fOR(i,a,b) for(TY i=(a);i<(b);i=-~i)
#define ROF(i,a,b) for(TY i=(a);i>=(b);i=~-i)
#define rOF(i,a,b) for(TY i=(a);i>(b);i=~-i)
#define EDG(i,u) for(TY i=hed[u];i;i=nxt[i])
using namespace std;
typedef long long ll;
const TY M=998244353;
typedef unsigned long long ull;
TY _abs(TY a){return a<0?-a:a;}
TY maxn(TY a,TY b){return a>b?a:b;}
TY minn(TY a,TY b){return a<b?a:b;}
inline void updmx(TY &x,TY y){if(x<y)x=y;}
inline void updmn(TY &x,TY y){if(x>y)x=y;}
inline void add(TY &x,TY y){if((x+=y)>=M)x-=M;}
TY gcd(TY a,TY b){return b?gcd(b,a%b):a;}
TY qp(TY a,TY b){TY ans=1;do{if(1&b)ans=ans*a%M;a=a*a%M;}while(b>>=1);return ans;}
char getc(){char ch=getchar();while(ch==' '||ch=='\n'||ch=='\r')ch=getchar();return ch;}
TY qr(){
	char ch=getchar();TY s=0,x=1;
	for(;ch<'0'||ch>'9';ch=getchar())if(ch=='-')x=-1;
	for(;ch>='0'&&ch<='9';ch=getchar())s=s*10+ch-'0';return x*s;
}void qw(TY a){if(a>9)qw(a/10);putchar(a%10+'0');}
void qw(TY a,char ch){
	if(a<0){a=-a;putchar('-');}
	if(a>9)qw(a/10);putchar(a%10+'0');
	if(ch)putchar(ch);
}TY n=qr(),dp[MAXN][MAXN],l,r,tim,ct,ans[MAXN];
TY js(TY L,TY R,TY k){//[L,R]从k这里断开得到的值
	tim=minn(k,n-k);l=r=0;//tim即经过时间
	if(tim<k){l=maxn(L-tim,1);r=k-tim;}
	if(tim<n-k){r=minn(R+tim,n);l=k+1+tim;}
	return dp[l][r]+tim;
}void findans(TY l,TY r,TY det){
	//找方案，det即为这里的区间与初始位置对应的偏差
	if(l==r){ans[l+det]=++ct;return;}
	fOR(k,l,r)if(js(l,r,k)==dp[l][r]){
		if(k==n-k){
			FOR(i,l,k)ans[i+det]=++ct;
			rOF(i,r,k)ans[i+det]=++ct;break;
		}tim=minn(k,n-k);
		if(tim<k){
			FOR(i,l-tim,0)ans[i+det+tim]=++ct;
			rOF(i,r,k+1)ans[i+det]=++ct;
			findans(maxn(l-tim,1),k-tim,det+tim);
			ans[k+1+det]=++ct;
		}else{
			rOF(i,r+tim,n)ans[i+det-tim]=++ct;
			fOR(i,l,k)ans[i+det]=++ct;
			findans(k+1+tim,minn(r+tim,n),det-tim);
			ans[k+det]=++ct;
		}break;
	}
}int main(){
	if(n==1){putchar('1');return 0;}
	if(n==2){printf("1 2");return 0;}
	n-=2;fOR(i,1,n)ROF(j,n-i,1)fOR(k,j,i+j)
		updmx(dp[j][i+j],js(j,i+j,k));
	//注意这里一定要按长度转移，因为转移的位置不一定被原来的包含
	findans(1,n,0);qw(n+2,' ');
	FOR(i,1,n)qw(ans[i],' ');
	qw(n+1);return 0;
}
```
