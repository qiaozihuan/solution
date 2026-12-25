感觉就，纯纯一个大陶题。

本题不需要~~线段树这种高级数据结构，~~，因此我靠树状数组喜提最优解。

考虑对于有序三元组 $(x,y,z)$ 怎么算贡献。

调整法容易证明 $(x,y,z)$ 最终一定取值集合为初始取值集合的子集。所以陶一下可以发现贡献就是 

- $x\leq z,y>z$ : $\min(b,c)(y-z)$。

- $y\leq z,x>z$ : $\min(a,c)(x-z)$。

- $x\geq y>z,\min((x-z)c,(y-z)c+(x-y)a,(x-z)a+(y-z)b)$。

- $z<x<y,\min((y-z)c,(x-z)c+(y-x)b,(x-z)a+(y-z)b)$。

前面两种情况是较为简单的。

然后 $c\geq a+b$ 的时候后面两种的 $\min$ 取值一定为最后那个，而这时候关于三个元素是独立的，所以简单树状数组统计一下即可。$c<a+b$ 时一定不取最后那个。

对于第三种情况，在 $c\leq a$ 的时候取第一个否则取第二个。第四种情况同理。

然后考虑算答案，这里只取一种情况为例，别的同理。

对于第四种情况，我们需要算满足 $y>x,y>z,x>z$ 的 $(x-z)c+(y-x)b=x(c-b)+by-cz$，拆贡献后 $x$ 的部分算后面 $y>x,z<x$ 的和，可以容斥成所有 $y>x$ 的 $y$ 与后面的逆序对个数之和减去所有 $y>x,z\geq x$ 的逆序对个数，这个可以再容斥成顺序对个数就容易算了。

反正对于各种情况的容斥大体想法就是把 $x,z$ 之间的限制去掉，然后尽量让两侧符号相同从 $x,z$ 的角度统计。

代码：

```cpp
#define il inline
#define pii pair<int,int>
#define fi first
#define se second
using namespace std;
typedef long long ll;
typedef unsigned int uint;
il int ab(int x){return x>=0?x:-x;}
const int N=5e5+5;const ll inf=2e18;
int n,m;uint ans,s[N],d[N],a,b,c;
il uint calc(uint x,uint y,uint z){
	if(x<=z && y<=z) return 0u;
	if(x<=z && y>z) return 1u*min(b,c)*(y-z);
	if(x>z && y<=z) return 1u*min(a,c)*(x-z);
	if(x<=y){
		if(c<=b) return 1u*(y-z)*c;
		return 1u*(x-z)*c+1u*(y-x)*b;
	}
	else{
		if(c<=a) return 1u*(x-z)*c;
		return 1u*(y-z)*c+1u*(x-y)*a;
	}
}
struct BIT{
	uint t[N];
	il BIT(){memset(t,0,sizeof(t));}
	il void clear(){for(int i=0;i<=m;++i) t[i]=0;}
	il void add1(int x,uint v){while(x<=m) t[x]+=v,x+=(x&-x);}
	il uint get1(int x){uint ret=0;while(x) ret+=t[x],x-=(x&-x);return ret;}
}A,B,C,D;
uint x,y,z,u,v,w,g[N],h[N],f[N],ff[N],gg[N],g1[N],g2[N];
il uint FF(uint x){
    if(!x) return 0;
    uint y=x-1;if(x&1) y>>=1;else x>>=1;
    return x*y;
}
int main(){
	scanf("%d%u%u%u",&n,&a,&b,&c);
	for(int i=1;i<=n;++i) s[i]=read(),d[i]=s[i];
	sort(d+1,d+1+n);m=unique(d+1,d+1+n)-d-1;
	for(int i=1;i<=n;++i) s[i]=lower_bound(d+1,d+1+m,s[i])-d;
	if(c>=a+b){
		uint ss1=0,ss2=0;
		for(int i=n;i;--i){
			w=(1u*d[s[i]]*A.get1(s[i]-1)-B.get1(s[i]-1));
			ss1-=(i+1u)*w,ss1+=(1u*d[s[i]]*C.get1(s[i]-1)-D.get1(s[i]-1));
			ss2+=(i-1u)*w;
			A.add1(s[i],1u),B.add1(s[i],d[s[i]]);
			C.add1(s[i],1u*i),D.add1(s[i],1u*d[s[i]]*i);
		}
		ans=ss1*a+ss2*b;
		printf("%u",ans);
		exit(0);
	}
	uint ss1=0,ss2=0;
	if(c<=a){
        for(int i=n;i;--i) g[i]=A.get1(s[i]),A.add1(s[i],1),ss1+=c*d[s[i]]*FF(g[i]);A.clear();
        for(int i=1;i<=n;++i) h[i]=i-1-(f[i]=A.get1(s[i]-1)),A.add1(s[i],1);A.clear();
        for(int i=1;i<=n;++i) ff[i]=A.get1(s[i]-1),A.add1(s[i],f[i]);A.clear();
        uint ss=0;for(int i=1;i<=n;++i) ss1-=c*d[s[i]]*(ss-FF(A.get1(s[i]-1))+ff[i]),A.add1(s[i],1),ss+=h[i];A.clear();
	}
	else{
        for(int i=1;i<=n;++i) g[i]=i-1-A.get1(s[i]),gg[i]=i-1-A.get1(s[i]-1),A.add1(s[i],1);A.clear();
        for(int i=n;i;--i) ss1+=(c-a)*d[s[i]]*gg[i]*(h[i]=A.get1(s[i]-1)),A.add1(s[i],1);A.clear();
        for(int i=n;i;--i) ss1+=a*d[s[i]]*A.get1(s[i]),A.add1(s[i],h[i]);A.clear();
        ll ss=0;for(int i=1;i<=n;++i) ss1-=c*d[s[i]]*(ss-A.get1(s[i])),ss+=gg[i],A.add1(s[i],gg[i]);A.clear();
        for(int i=n;i;--i) ff[i]=A.get1(s[i]),A.add1(s[i],h[i]);A.clear();
        for(int i=n;i;--i) ss1+=a*d[s[i]]*(FF(A.get1(s[i]))-ff[i]),A.add1(s[i],1);A.clear();
        for(int i=1;i<=n;++i) g[i]=i-1-(gg[i]=A.get1(s[i]-1)),A.add1(s[i],1);A.clear();
        for(int i=1;i<=n;++i) ff[i]=A.get1(s[i]-1),A.add1(s[i],gg[i]);A.clear();
        for(int i=1;i<=n;++i) ss1-=a*d[s[i]]*(A.get1(s[i])-FF(gg[i])+ff[i]),A.add1(s[i],g[i]);A.clear();
	}
	if(c<=b){
		for(int i=1;i<=n;++i) g[i]=A.get1(s[i]-1),A.add1(s[i],1);
		A.clear();
		for(int i=n;i;--i){
			ss2+=g[i]*(d[s[i]]*A.get1(s[i]-1)-B.get1(s[i]-1));
			A.add1(s[i],1),B.add1(s[i],d[s[i]]);
		}
		ss2*=c;
	}
	else{
		uint ss=0;
        for(int i=n;i;--i) g2[i]=g[i]=A.get1(s[i]-1),h[i]=n-i-g[i],A.add1(s[i],1);A.clear();
		ss=0;for(int i=n;i;--i) ff[i]=ss-A.get1(s[i]-1),A.add1(s[i],h[i]),ss+=h[i];A.clear();
		ss=0;for(int i=n;i;--i) ss2+=(c-b)*d[s[i]]*((ss-A.get1(s[i]))-(FF(h[i])-ff[i])),ss+=g[i],A.add1(s[i],g[i]);A.clear();
		for(int i=1;i<=n;++i) g[i]=gg[i]=i-1-A.get1(s[i]),h[i]=i-1-(g1[i]=A.get1(s[i]-1)),A.add1(s[i],1);A.clear();
		ss=0;for(int i=1;i<=n;++i) ss2-=c*d[s[i]]*(FF(g[i])-(ss-A.get1(s[i]))),A.add1(s[i],h[i]),ss+=h[i];A.clear();
		for(int i=1;i<=n;++i) ss2+=b*d[s[i]]*g1[i]*g2[i];
		ss=0;for(int i=1;i<=n;++i) ff[i]=(ss-A.get1(s[i])),A.add1(s[i],i-1u),ss+=i-1u;A.clear();
		for(int i=1;i<=n;++i) ss2-=b*d[s[i]]*(ff[i]-FF(gg[i]));
	}
	ans=ss1+ss2;
	printf("%u",ans);
    return 0;
}
```
