# [众数](https://www.luogu.com.cn/problem/P11398)

## 思路

- 暴力就不讲了，很简单，可以改变的位置暴力改就可以了，复杂度是 $O(\sum k+nm)$ 的。

- 从普通分块开始，正常分块后，每个块维护这个块及前面块中每个数出现的次数和众数，修改的时候在右端点在这个点后面的块都可以修改，单次的修改的复杂度为 $O(\sqrt n)$。

- 查询时依旧是从后往前找，注意到块内我们并没有记录，所以从后往前枚举块时，使用前面的块记录答案，处理这个块时，从前向后将出现次数累计在前面块的答案上，算完块内每个点的答案后将贡献减去即可，相当于扫到答案所在的块的第一个元素，单次的查询复杂度为 $k$。

::::info[查询]
```cpp
inline int query(){
	int sum=0,q; read(q);
	F(i,tot,1){
		int big=mode[i-1];
		f(j,R[i-1]+1,R[i]){
			cnt[i-1][b[j]]+=a[j];
			if(cnt[i-1][b[j]]>cnt[i-1][big]||(cnt[i-1][b[j]]==cnt[i-1][big]&&b[j]>big)) big=b[j];
			val[j]=big*a[j];
		}
		f(j,R[i-1]+1,R[i]) cnt[i-1][b[j]]-=a[j];
		F(j,R[i],R[i-1]+1){
			sum^=val[j];
			if(sum==q) return n-j+1;
		}
	}
	return 0;
}
```
::::

- 注意到时间复杂度是 $O(\sum k+m\sqrt n)$，可不可以过去我也不知道，所以可以继续优化，如果用倍增的方式分块，那么单次修改的复杂度就是 $O(\log n)$ 的。查询是一样的，就可以优化到 $O(\sum k+m\log n)$ 了。

::::info[Code]
```cpp
#include<bits/stdc++.h>
#define int long long
#define f(i,j,k) for(int i=j;i<=k;i++)
#define F(i,j,k) for(int i=j;i>=k;i--)
namespace quick{
#define tp template<typename Type>
	namespace in{
		inline char getc(){
			static char buf[1<<23],*p1=buf,*p2=buf;
			return p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++;
		}
		inline int read(char *s){
			*s=getc();
			while(isspace(*s)){*s=getc();if(*s==EOF) return 0;}
			while(!isspace(*s)&&*s!=EOF){s++;*s=getc();}
			*s='\0'; return 1;
		}
		tp inline int read(Type &x){
			x=0;bool k=false;char c=getc();
			while(!isdigit(c)){k|=(c=='-');c=getc();if(c==EOF) return 0;}
			while(isdigit(c)){x=(x<<1)+(x<<3)+(c^48);c=getc();}
			x*=(k?-1:1); return 1;
		}
		template <typename Type,typename... Args>
		inline int read(Type &t,Args &...args){
			int res=0;
			res+=read(t);res+=read(args...);
			return res;
		}
	}
	using in::read;
	namespace out{
		char buf[1<<23];int p1=-1;const int p2=(1<<23)-1;
		inline void flush() {
			fwrite(buf,1,p1+1,stdout);
			p1=-1;
		}
		inline void putc(const char &c){
			if(p1==p2) flush();
			buf[++p1]=c;
		}
		inline void write(char *s){
			while(*s!='\0') putc(*s),s++;
		}
		tp inline void write(Type x){
			static char buf[30];int p=-1;
			if(x<0) {putc('-');x=-x;}
			if(x==0) putc('0');
			else for(;x;x/=10) buf[++p]=x%10+48;
			for(;p!=-1;p--) putc(buf[p]);
		}
		inline void write(char c) {putc(c);}
		template <typename Type,typename... Args>
		inline void write(Type t,Args ...args){
			write(t);write(args...);
		}
	}
	using out::write;
	using out::flush;
	tp inline Type max(const Type a,const Type b){
		if(a<b) return b;
		return a;
	}
	tp inline Type min(const Type a,const Type b){
		if(a<b) return a;
		return b;
	}
	tp inline Type abs(const Type a){
		return a>=0?a:-a;
	}
#undef tp
}
using namespace quick;
const int maxn=3e5+10;
int T,n,m,a[maxn],b[maxn],val[maxn],R[24],tot,cnt[24][maxn],mode[24];
inline void modify(){
	int x,y; read(x,y); a[x]+=y;
	f(i,1,tot) if(x<=R[i]){
		cnt[i][b[x]]+=y;
		if(cnt[i][b[x]]>cnt[i][mode[i]]||(cnt[i][b[x]]==cnt[i][mode[i]]&&b[x]>mode[i])) mode[i]=b[x];
	}
}
inline int query(){
	int sum=0,q; read(q);
	F(i,tot,1){
		int big=mode[i-1];
		f(j,R[i-1]+1,R[i]){
			cnt[i-1][b[j]]+=a[j];
			if(cnt[i-1][b[j]]>cnt[i-1][big]||(cnt[i-1][b[j]]==cnt[i-1][big]&&b[j]>big)) big=b[j];
			val[j]=big*a[j];
		}
		f(j,R[i-1]+1,R[i]) cnt[i-1][b[j]]-=a[j];
		F(j,R[i],R[i-1]+1){
			sum^=val[j];
			if(sum==q) return n-j+1;
		}
	}
	return 0;
}
inline void work(){
	read(T,n,m);
	f(i,1,n) read(a[i],b[i]);
	int tmp=n;
	while(R[tot]<n) ++tot,R[tot]=R[tot-1]+((tmp+1)>>1),tmp=(tmp+1)>>1;
	R[tot]=n;
	f(i,1,tot){
		mode[i]=mode[i-1]; f(j,1,n) cnt[i][j]=cnt[i-1][j];
		f(j,R[i-1]+1,R[i]){
			cnt[i][b[j]]+=a[j];
			if(cnt[i][b[j]]>cnt[i][mode[i]]||(cnt[i][b[j]]==cnt[i][mode[i]]&&b[j]>mode[i])) mode[i]=b[j];
		}
	}
	while(m--){
		int opt; read(opt);
		if(opt==1) modify();
		else write(query(),'\n');
	}
}
signed main(){work();flush();return !!!!!("YZren");}
```
::::
