## 题意

支持区间加、区间异或和对 $2^m$ 取模，其中 $1 \le m \le 10$。

## 思路

值域很小，考虑维护权值数组。

因为 $x \oplus x = 0$，$0 \oplus x = x$，所以我们只关心一个数区间内出现次数的**奇偶性**，想到 `bitset` 维护权值数组奇偶性，区间合并时只需将对应 `bitset` 异或起来。并且，只需要维护**模意义下的**权值数组奇偶性。

首先一个模意义下加法可以理解为 `bitset` 循环左移 $x$ 位，给出代码示例：

```cpp;
b=(b<<x)|(b>>(1024-x))//1024 是 bitset 对象 b 在声明时的长度
```

发现这具有结合律，可以使用线段树维护,每个节点是一个长度 $1024$ 的 `bitset`。

对于查询，我们先用线段树查询出对应区间的权值数组，然后暴力查询 $0$ 到 $1023$ 中的每一个数的奇偶性，出现奇数次就将答案异或这个数。

## Code

```cpp
#include <bits/stdc++.h>
using namespace std;
namespace IO{//by cyffff
    int len=0;
    char ibuf[(1<<20)+1],*iS,*iT,out[(1<<26)+1];
    #ifdef ONLINE_JUDGE
    #define gh() (iS==iT?iT=(iS=ibuf)+fread(ibuf,1,(1<<20)+1,stdin),(iS==iT?EOF:*iS++):*iS++)
    #endif
    #ifndef ONLINE_JUDGE
    #define gh() getchar()
    #endif
    inline int read(){
        char ch=gh();
        int x=0;
        while(ch<'0'||ch>'9') ch=gh();
        while(ch>='0'&&ch<='9') x=x*10+(ch^48),ch=gh();
        return x;
    }
    inline void putc(char ch){
        out[len++]=ch;
    }
    inline void write(int x){
        if(x>9)write(x/10);
        out[len++]=x%10+48;
    }
    inline void flush(){
        fwrite(out,1,len,stdout);
        len=0;
    }
}
using IO::read;
using IO::write;
using IO::flush;
using IO::putc;
const int Bitsize=1024;
typedef bitset<Bitsize> node;
const int maxn=1e5+5;
node trr[maxn<<2];
int tag[maxn<<2];
int n,m,op,x,y,z,q;
int a[maxn];
#define ls (p<<1)
#define rs (ls|1)
inline void pushdown(int p){
	if(tag[p]){
		tag[ls]+=tag[p];
		tag[rs]+=tag[p];
		tag[ls]&=1023;
		tag[rs]&=1023;
		trr[ls]=(trr[ls]>>(Bitsize-tag[p]))|(trr[ls]<<tag[p]);
		trr[rs]=(trr[rs]>>(Bitsize-tag[p]))|(trr[rs]<<tag[p]);
		tag[p]=0;
	}
}
inline void pushup(int p){
	trr[p]=trr[ls]^trr[rs];
}
inline void build(int p,int l,int r){
	if(l==r){
		trr[p][a[l]]=1;
		return;
	}
	int mid=(l+r)>>1;
	build(ls,l,mid);
	build(rs,mid+1,r);
	pushup(p);
}

inline void modify(int p,int st,int ed){
	if(x<=st&&ed<=y){
		trr[p]=(trr[p]>>(Bitsize-z))|(trr[p]<<z);
		tag[p]+=z;
		tag[p]&=1023;
		return;
	}
	pushdown(p);
	int mid=(st+ed)>>1;
	if(x<=mid) modify(ls,st,mid);
	if(mid<y) modify(rs,mid+1,ed);
	pushup(p);
}
inline void query(int p,int st,int ed,node &res){
	if(x<=st&&ed<=y){
		res^=trr[p];
		return;
	}
	pushdown(p);
	int mid=(st+ed)>>1;
	if(x<=mid) query(ls,st,mid,res);
	if(mid<y) query(rs,mid+1,ed,res);
}
node res;
int ans;
int mask;
int main(){
	n=read(),m=read(),q=read();
	mask=(1<<m)-1;
	for(int i=1;i<=n;++i) a[i]=read()&1023;
	build(1,1,n);
	
	while(q--){
		op=read();
		x=read();
		y=read();
		ans=0;
		if(op==1){
			z=read()&1023;
			modify(1,1,n);
		}else{
			res.reset();
			ans=0;
			query(1,1,n,res);
			for(int i=0;i<Bitsize;++i) ans^=res[i]*i;
			write(ans&mask);
			putc('\n');
		}
	}
	flush();
}
```
