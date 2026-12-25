谁不喜欢不会被卡的无旋平衡树呢。也被校内的模拟赛搬去当赛题了，趁这个机会写个题解。
## How
首先同样，通项公式是 $a_n = t_n \times (\frac{2}{5})^n$，其中 $t_n$ 为 $n$ 这个位置最后一次被操作覆盖的 $t \times (\frac{2}{5})^{p-l}$。

然后这是区间推平，显然是可以用珂朵莉树的，可惜在校内模拟赛中被卡了，于是又来一篇平衡树的题解吧。

我们实现一颗平衡树，其中的 `split` 变成按长度分割，`merge` 和普通的平衡树一样，节点里存的值就是这个点所代表的原序列的一段区间的和（等比数列求和），左右端点与长度，然后 `pushup` 就把这棵树的总和与总长计算一下。

推平时就把 $1 \sim l-1$ 的树，$l \sim r$ 的树，与 $r \sim n$ 的树给割出来，然后把 $l \sim r$ 的树给重新变成一个赋值为一个值的节点，最后再合并回去。

查询时同理，就直接输出 $l \sim r$ 的树的总和，再合并回去就可以了。

虽然这个做法在随机数据下是没有珂朵莉树跑的快的，勉勉强强最优解榜前五（第一是我写的珂朵莉树），但也可以随便吊打当时的动态开点线段树了（甚至线段树还有些实现不好的被数据卡掉了），也是作为区间赋值的一大利器了。
## Code

```cpp
#include<bits/stdc++.h>
#include<bits/extc++.h>
#define ll long long
#define sjh0626s return
#define code 0
// #define int ll
#define gp_hasht __gnu_pbds::gp_hash_table
#define PII pair<int,int>
#define all(v) v.begin(),v.end()
using namespace std;
#define cin qin //省去ctrl+r
#define cout qout
namespace FastIO{
#ifdef ONLINE_JUDGE
	const int maxn=1<<20;
	char _in[1<<20],_out[1<<20],*_p1=_in,*_p2=_in,*_p3=_out;
#define getchar() (_p1==_p2&&(_p2=(_p1=_in)+fread(_in,1,maxn,stdin),_p1==_p2)?EOF:*_p1++)
#define flush() (fwrite(_out,1,_p3-_out,stdout))
#define putchar(x) (_p3==_out+maxn&&(flush(),_p3=_out),*_p3++=(x))
#define cin qin
#define cout qout
	class Flush{public:~Flush(){flush();}}_;
#endif
	class FastInput{
	public:
		inline char read(char &x){do{x=getchar();}while(isspace(x));return x;}
		inline void read(char *x){static char ch;read(ch);do{*(x++)=ch;}while(!isspace(ch=getchar())&&~ch);}
		inline void read(string &x){static char ch;read(ch),x.clear();do{x+=ch;}while(!isspace(ch=getchar())&&~ch);}
		template<typename T>
		inline void read(T &x){
			x=0;T f=1;char ch=getchar();
			while (ch<'0'||ch>'9'){if (ch=='-') f=-1;ch=getchar();}
			while (ch>='0'&&ch<='9'){x=x*10+ch-48;ch=getchar();}
			x*=f;
		}
		template<typename T>FastInput &operator>>(T &x){read(x);return *this;}
	};
	class FastOut {
	public:
		template<typename T>
		inline void write(T x){
			if(x<0){putchar('-'),write<T>(0-x);return;}
			static T sta[300];
			int top=0;
			do{sta[top++]=x%10,x/=10;}while(x);
			while(top)putchar(sta[--top]+48);
		}
		inline char write(const char &x){return putchar(x);}
		template<typename T>inline void write(T *x){while(*x)putchar(*(x++));}
		inline void write(const string &x){for(int i=0,len=x.length();i<len;++i)putchar(x[i]);}
		template<typename T>FastOut &operator<<(T x){write(x);return *this;}
	};
}
FastIO::FastInput qin;
FastIO::FastOut qout;
int T=1,n,m,l,r,t,p,op,lstans,rt;
constexpr int mod=1e9+9,phm=1e9+8;
constexpr int invq=666666671,q=400000004,sqr=32000;
int pw5[32010][2];
inline int qpow(int b){
    b=(b%phm+phm)%phm;
	return 1ll*pw5[b%sqr][0]*pw5[b/sqr][1]%mod;
}
inline void init(){
	pw5[0][0]=1;
	for(int i=1;i<=sqr;i++)pw5[i][0]=1ll*pw5[i-1][0]*q%mod;
	pw5[0][1]=1;
	for(int i=1;i<=sqr;i++)pw5[i][1]=1ll*pw5[i-1][1]*pw5[sqr][0]%mod;
}
mt19937 gen(time(0));
namespace FHQ_Treap{
    struct node{
	    int l,r,siz,len,K,val,sum;
	    unsigned int fix;
    }fhq[500010];
    int cnt=0;
    void pushup(int x){
    	fhq[x].siz=fhq[x].len+fhq[fhq[x].l].siz+fhq[fhq[x].r].siz;
	    fhq[x].sum=1ll*(1ll*fhq[x].val+fhq[fhq[x].l].sum+fhq[fhq[x].r].sum)%mod;
    }
    int assign(int k,int l,int r){
    	int p=++cnt;
	    int nowv=1ll*(qpow(r+1)-qpow(l)+mod)*k%mod*invq%mod;
    	fhq[p].K=k;
	    fhq[p].l=fhq[p].r=0;
	    fhq[p].siz=fhq[p].len=r-l+1;
	    fhq[p].sum=fhq[p].val=nowv;
	    fhq[p].fix=gen();
    	return cnt;
    }
    int merge(int x,int y){
    	if(!x||!y)return x+y;
    	if(fhq[x].fix>fhq[y].fix){
    		fhq[x].r=merge(fhq[x].r,y);
	    	pushup(x);
		    return x;
	    }
    	else{
	    	fhq[y].l=merge(x,fhq[y].l);
		    pushup(y);
    		return y;
    	}
    }
    void split(int x,int siz,int &a,int &b,int L){ //前 siz 分割给 a
    	if(!x){a=b=0;return;}
    	if(fhq[fhq[x].l].siz>=siz){
	    	b=x;
		    split(fhq[b].l,siz,a,fhq[b].l,L);
		    pushup(b);
	    }    
	    else if(fhq[fhq[x].l].siz+fhq[x].len>siz){
		    siz-=fhq[fhq[x].l].siz;
		    L+=fhq[fhq[x].l].siz;
		    a=assign(fhq[x].K,L,L+siz-1);
		    b=assign(fhq[x].K,L+siz,L+fhq[x].len-1);
		    fhq[a].l=fhq[x].l,fhq[b].r=fhq[x].r;
		    pushup(a),pushup(b);
    	}
	    else{
		    siz-=fhq[fhq[x].l].siz+fhq[x].len;
		    L+=fhq[fhq[x].l].siz+fhq[x].len;
		    a=x;
		    split(fhq[a].r,siz,fhq[a].r,b,L);
		    pushup(a);
	    }
    }
}
using namespace FHQ_Treap;
void solve(){
	cin>>n>>m;
	init();
	rt=cnt=1;
	fhq[1].siz=fhq[1].len=n,fhq[1].sum=0,fhq[1].fix=gen();
	for(int i=1;i<=m;i++){
		cin>>op>>l>>r;
		l^=lstans,r^=lstans;
		int t1,t2,t3;
		split(rt,l-1,t1,t2,1); //t1 = [1,l-1]
		split(t2,r-l+1,t2,t3,l); //t2 = [l,r] t2 = [r+1,n] 
		if(op==1){
			cin>>t>>p;
			//将 l,r 的 K 赋值为 t*qpow(p-l)
			t=1ll*t*qpow(p-l)%mod;
			rt=merge(merge(t1,assign(t,l,r)),t3); //替换
		}
		else{
			lstans=(fhq[t2].sum+mod)%mod;
			cout<<lstans<<"\n";
			rt=merge(merge(t1,t2),t3);
		}
	}
}
signed main(){
//	freopen("series.in","r",stdin);
//	freopen("series.out","w",stdout);
	//cin>>T;
	while(T--)solve();
	sjh0626s code;
}
```
