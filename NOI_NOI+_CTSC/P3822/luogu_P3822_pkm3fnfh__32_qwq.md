$O(n\log^2n)$ 超绝超爽算法！

发现问题和二进制相关，考虑模拟。

考虑拿 `set` 维护 $1$ 的位置。

- 减法

在某一位 $i$ 减去 $1$：

注意到这个时候这个时候应该向高位找到一个离它最近的 $1$，向这一位 $j$ 借位。

那么 $j$ 这一位借位，变成 $0$，后面的位都得到了，变成 $1$。

那么相当于 $i$ 到 $j-1$ 位都变成了 $1$。

那么直接一个一个插入肯定是不行的。

于是可以想到拿 `set` 维护 $1$ 的区间。

注意：这些区间是彼此不相交，不可合并的，具体来说就是 $r_1+1<l_2$。（这是个很重要的实现细节）

- 加法

在某一位 $i$ 加上 $1$：

考虑的是进位。

于是我们直接在 `set` 里面找到覆盖了 $i$ 的区间，如果没有就插入一个 $[i,i]$ 的区间，注意要和左右区间合并。

注意到加入是 $[l,r]$ 覆盖了 $i$，那么 $[l,i-1]$ 无影响，直接插入回 `set`。$[i,r]$ 进位就进到了 $r+1$。那么插入 $[r+1,r+1]$ 的区间即可，注意仍然要和左右合并。

- 查询

思路基本同上。

找到覆盖 $k$ 的区间，不存在就是 $0$，存在就是 $1$。

时间复杂度 $O(n\log^2n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
struct node{
	int l,r;
	inline bool operator <(const node &o) const{ return l<o.l; }
};
set<node> s;
int q,t1,t2,t3,len=-1;
inline void ins(int pos){
	auto it=s.upper_bound(node({pos,pos}));
	int l=pos,r=pos;
	if(it!=s.begin()&&(it->l)==pos+1) r=(it->r);
	if(it==s.begin()){
		if(r!=pos) s.erase(it);
		s.insert(node({pos,r}));
		return;
	}
	--it;
	if((it->r)==pos-1) l=(it->l);
	if(l!=pos) s.erase(it);
	if(r!=pos) s.erase(s.find(node({pos+1,r})));
	s.insert(node({l,r}));
}
inline char gc(){
    static char buf[1000010],*p1=buf,*p2=buf;
    return p1==p2&&(p2=(p1=buf)+fread(buf,1,1000010,stdin),p1==p2)?EOF:*p1++;
}
inline void read(int &x){
    int f=1;
	x=0;
    static char s=gc();
    while(s<'0'||s>'9') f=(s=='-'?-1:1),s=gc();
    while(s>='0'&&s<='9') x=(x<<3)+(x<<1)+(s^48),s=gc();
    x*=f;
}
static char buf[1000010];
inline void flush(){
    fwrite(buf,1,len+1,stdout);
    len=-1;
}
inline void __PC(const char x){
    if(len == 1000000) flush();
    buf[++len]=x;
}
int main(){
	freopen("P3822_3.in","r",stdin);
	read(q),read(t1),read(t2),read(t3);
	while(q--){
		int op;
		read(op);
		if(op==1){
			int a,b;
			read(a),read(b);
			cout<<a<<endl;
			if(!a) continue;
			if(a>0){
				for(int i=0,mx=log2(a);i<=mx;++i) if((a>>i)&1){
					auto it=s.upper_bound(node({i+b,i+b}));
					if(it==s.begin()){
						ins(i+b);
						continue;		
					}						
					--it;
					int l=(it->l),r=(it->r);
					if(i+b>r){
						ins(i+b);
						continue;		
					}
					s.erase(it);
					if(i+b!=l) s.insert(node({l,i+b-1}));
					ins(r+1);
				} 
			} else{
				a=-a;
				for(int i=log2(a);~i;--i) if((a>>i)&1){
					auto it=s.upper_bound(node({i+b,i+b}));
					int l,r;
					if(it!=s.begin()){
						--it;
						l=(it->l),r=(it->r);
						if(r>=i+b){
							s.erase(it);
							if(i+b!=l) s.insert(node({l,i+b-1}));	
							if(i+b!=r) s.insert(node({i+b+1,r}));
							continue;
						}
						++it;
					}
					l=(it->l),r=(it->r);
					int L=i+b;
					s.erase(it);
					it=s.upper_bound(node({i+b-1,i+b-1}));
					if(it!=s.begin()){
						--it;
						if((it->r)==i+b-1) L=(it->l),s.erase(it);
					}
					if(l!=r) s.insert(node({l+1,r}));
					s.insert(node({L,l-1}));
				}
			}
		} else{
			int k;
			read(k);
			auto it=s.upper_bound(node({k,k}));
			if(it==s.begin()){
				__PC('0'),__PC('\n');
				continue;
			}
			--it;
			if(k>(it->r)) __PC('0'),__PC('\n');
			else __PC('1'),__PC('\n');
		}
	}
	flush();
	return 0;
}
```
