# 题面

[P4559 [JSOI2018] 列队](https://www.luogu.com.cn/problem/P4559)

# 解法

结论：参与列队的 $r-l+1$ 个学生相对位置不变，一定能得到一组最优解。

略证：设有 $i,j$ 两人，列队前 $a_i<a_j$，列队后 $a_i>a_j$，我们把二者列队后的坐标互换，体力值消耗一定不劣。

设 $rk_i$ 表示学生 $i$ 在参与列队的同学中第 $rk_i$ 小，据“结论”得学生 $i$ 列队后坐标应为 $K+rk_i-1$，分讨：

一、学生 $i$ 向左移动，耗费体力值 $a_i-(K+rk_i-1)$。

二、学生 $i$ 向右移动，耗费体力值 $(K+rk_i-1)-a_i$。

主席树维护 $a_{l\sim r}$ 的权值线段树。

$s(l,r)$ 表示 $\in[l,r]$ 的 $a_i$ 个数。

$f(l,r,k)$ 表示把 $a_i\in[l,r]$ 放进 $[k,k+s(l,r)-1]$ 的最小体力值消耗。

一、如果 $s(l,r)=0$，$f(l,r,k)=0$。

二、如果 $l\ge k$，所有人都应向左移动。

三、如果 $r\le k+s(l,r)-1$，所有人都应向右移动。

四、否则，$f(l,r,k)=f(l,mid,k)+f(mid+1,r,k+s(l,mid))$。

此时 $f(l,mid,k)$ 和 $f(mid+1,r,k+s(l,mid))$ 显然只有至多一者能执行四。

二三可用等差数列求和公式 + 区间权值和求得。

时复 $O((n+m)\log_2n)$。

# 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define FIO 
struct IO{
#ifdef FIO
const static int BUFSIZE=1<<20;char buf[BUFSIZE],obuf[BUFSIZE],*p1,*p2,*pp;inline char getchar(){return(p1==p2&&(p2=(p1=buf)+fread(buf,1,BUFSIZE,stdin),p1==p2)?EOF:*p1++);}inline void putchar(char x){((pp-obuf==BUFSIZE&&(fwrite(obuf,1,BUFSIZE,stdout),pp=obuf)),*pp=x,pp++);}inline void flush(){fwrite(obuf,1,pp-obuf,stdout);}IO(){fwrite("Warning: Macro 'FIO' has been defined, keyboard input will be ignored.\n",1,71,stderr);p1=buf,p2=buf,pp=obuf;}~IO(){fwrite(obuf,1,pp-obuf,stdout);}
#else
int(*getchar)()=&::getchar;int(*putchar)(int)=&::putchar;inline void flush(){};
#endif
string sep=" ";int k=2;template<typename Tp,typename enable_if<is_integral<Tp>::value>::type* =nullptr>inline int read(Tp&s){int f=1;char ch=getchar();s=0;while(!isdigit(ch)&&ch!=EOF)f=(ch=='-'?-1:1),ch=getchar();while(isdigit(ch))s=s*10+(ch^48),ch=getchar();s*=f;return ch!=EOF;}template<typename Tp,typename enable_if<is_floating_point<Tp>::value>::type* =nullptr>inline int read(Tp&s){int f=1;char ch=getchar();s=0;while(!isdigit(ch)&&ch!=EOF&&ch!='.')f=(ch=='-'?-1:1),ch=getchar();while(isdigit(ch))s=s*10+(ch^48),ch=getchar();if(ch==EOF)return false;if(ch=='.'){Tp eps=0.1;ch=getchar();while(isdigit(ch))s=s+(ch^48)*eps,ch=getchar(),eps/=10;}s*=f;return ch!=EOF;}inline int read(char&c){char ch=getchar();while(isspace(ch)&&ch!=EOF)ch=getchar();if(ch!=EOF)c=ch;return ch!=EOF;}inline int read(char*c){char ch=getchar();while(isspace(ch)&&ch!=EOF)ch=getchar();while(!isspace(ch)&&ch!=EOF)*(c++)=ch,ch=getchar();return ch!=EOF;}inline int read(string&s){s.clear();char ch=getchar();while(isspace(ch)&&ch!=EOF)ch=getchar();while(!isspace(ch)&&ch!=EOF)s+=ch,ch=getchar();return ch!=EOF;}inline int getline(char*c,const char&ed='\n'){char ch=getchar();while(ch!=ed&&ch!=EOF)*(c++)=ch,ch=getchar();return ch!=EOF;}inline int getline(string&s,const char&ed='\n'){s.clear();char ch=getchar();while(ch!=ed&&ch!=EOF)s+=ch,ch=getchar();return ch!=EOF;}template<typename Tp=int>inline Tp read(){Tp x;read(x);return x;}template<typename Tp,typename...Ts>int read(Tp&x,Ts&...val){return read(x)&&read(val...);}template<typename Tp,typename enable_if<is_integral<Tp>::value>::type* =nullptr>IO&write(Tp x){if(x<0)putchar('-'),x=-x;static char sta[20];int top=0;do sta[top++]=x%10+'0',x/=10;while(x);while(top)putchar(sta[--top]);return*this;}inline IO&write(const string&str){for(char ch:str)putchar(ch);return*this;}inline IO&write(const char*str){while(*str!='\0')putchar(*(str++));return*this;}inline IO&write(char*str){return write((const char*)str);}inline IO&write(const char&ch){return putchar(ch),*this;}template<typename Tp,typename enable_if<is_floating_point<Tp>::value>::type* =nullptr>inline IO&write(Tp x){const static long long pow10[]={1,10,100,1000,10000,100000,1000000,10000000,100000000,1000000000,10000000000,100000000000,1000000000000,10000000000000,100000000000000,1000000000000000,10000000000000000,100000000000000000,100000000000000000,100000000000000000};const auto&n=pow10[k];if(x==0){putchar('0'),putchar('.');for(int i=1;i<=k;++i)putchar('0');return*this;}if(x<0)putchar('-'),x=-x;long long d=(long long)(x+1e-12),y=(long long)(x*n+0.5);write(d),putchar('.');static char sta[20];int top=0;for(;top<k;y/=10)sta[top++]=y%10^48;while(top)putchar(sta[--top]);return*this;}template<typename Tp,typename...Ts>inline IO&write(Tp x,Ts...val){write(x);write(sep);write(val...);return*this;}template<typename...Ts>inline IO&writeln(Ts...val){write(val...);putchar('\n');return*this;}inline IO&writeln(void){putchar('\n');return*this;}template<typename Tp>inline IO&writeWith(Tp x,const string&s){write(x),write(s);return*this;}inline IO&setsep(const string&s){return sep=s,*this;}inline IO&setprecision(const int&K){return k=K,*this;}}io;
const int N=500005;
const int M=N*25;
typedef long long ll;
int n,m,a[N];
int root[N],idx;
int siz[M],ls[M],rs[M];
ll sum[M];
void modify(int &x,int y,int l,int r,int v){
	ls[x=++idx]=ls[y],rs[x]=rs[y],siz[x]=siz[y]+1,sum[x]=sum[y]+v;
	if(l==r) return;
	int mid=l+r>>1;
	if(v<=mid) modify(ls[x],ls[y],l,mid,v);
	else modify(rs[x],rs[y],mid+1,r,v);
}
ll query(int x,int y,int l,int r,int k){
	int sz=siz[x]-siz[y];
	ll sm=sum[x]-sum[y];
	if(!sz) return 0;
	if(l>=k) return sm-(ll)(k*2+sz-1)*sz/2;
	if(r<=k+sz-1) return (ll)(k*2+sz-1)*sz/2-sm;
	int mid=l+r>>1;
	return query(ls[x],ls[y],l,mid,k)+
	query(rs[x],rs[y],mid+1,r,k+(siz[ls[x]]-siz[ls[y]]));
}
int main(){
	io.read(n,m);
	int mx=0,mn=1e6; 
	for(int i=1;i<=n;i++) io.read(a[i]),mn=min(mn,a[i]),mx=max(mx,a[i]);
	for(int i=1;i<=n;i++) modify(root[i],root[i-1],mn,mx,a[i]);
	while(m--){
		int l,r,k;io.read(l,r,k);
		io.writeln(query(root[r],root[l-1],mn,mx,k));
	}
	return 0;
}
```
