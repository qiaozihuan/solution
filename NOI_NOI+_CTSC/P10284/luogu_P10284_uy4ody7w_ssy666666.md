平衡树有交合并板子题。我代码写得太史，卡了半天常才过。

考虑这个操作的实质，相当于是遍历到一个点 $i$，当前有一些询问，对于 $x \le 0$，让 $x$ 增加 $a_i$，对于 $x > 0$，让 $x$ 减少 $a_i$。

区间询问其实是好做的，我们考虑维护一颗平衡树，记录当前的所有询问，在询问的左端点把这个询问插入平衡树，并且记一下这个询问对应的节点编号，然后在右端点把这个询问取出来。

问题就在于怎么维护这个平衡树，考虑势能分析：

- 第一部分，对于 $x \in (0,a_i]$ 和 $x \in [-a_i,0]$ 的部分，是简单的，把这两部分先加或减去 $a_i$，你会发现他们之间没有交，直接合并即可。

- 第二部分，对于 $x < -2a_i$ 和 $x > 2a_i$，你会发现修改后他们和第一部分没有交，和第一部分直接合并即可。

- 第三部分，对于 $x \in [-2a_i,-a_i]$ 和 $x \in [a_i,2a_i]$ 的部分，你会发现他们和前两部分必定有交，考虑使用平衡树有交合并。

讲一下平衡树有交合并，和普通的合并不同的是，你合并 $u,v$，选择当前的根，然后把另一颗 Treap 按照根的值切开，再递归到两边去合并，代码大概长这样：

```cpp
int merge2(int u , int v) {
	if (!u or !v)	return u + v ;
	if (pri[u] > pri[v])	swap(u , v) ;
	
	push_down(u) ;
	
	int rt1 , rt2 ;
	split2(v , val[u] , rt1 , rt2) ;
	ls[u] = merge2(ls[u] , rt1) ;
	rs[u] = merge2(rs[u] , rt2) ;
	push_up(u) ;
	return u ;
}
```

考虑分析一下 Treap 里的**相同的元素**，你会发现他们永远不可能再在过程中被拆开，而有交合并其实相当于是把一个集合插入到另一个里面，由于优先级是随机的，上述过程可以近似于**启发式合并**，时间复杂度 $O(q \log^2 q)$。

这道题不能像[这个](https://www.luogu.com.cn/problem/CF702F)一样做势能分析暴力合并，只能使用有交并，二者的原理还是有一些不同的。

最后再讲一点卡常。

先把最终通过摆出来，可以进行一下对比：[AC 记录](https://www.luogu.com.cn/record/299079520)。

首先是你需要对相同键值的元素再通过一些东西来排序，不然的话树的深度可能会变深很多，虽然复杂度还是正确的。

然后推荐一种写法：

```cpp
bool opt = 0 ;
void split2(int u , int w , int& rt1 , int& rt2) {
	if (!u) {
		rt1 = rt2 = 0 ;
		return ;
	}
	
	push_down(u) ;
	
	if (val[u] < w or (val[u] == w and (opt ^= 1))) {
		rt1 = u ;
		split2(rs[u] , w , rs[u] , rt2) ;
	}
	else {
		rt2 = u ;
		split2(ls[u] , w , rt1 , ls[u]) ;
	}
	
	push_up(u) ;
}
```

[不做排序](https://www.luogu.com.cn/record/299122719)

还有就是平衡树随机的话真要卡常可以考虑换掉 mt19937，常数有点大，虽然不换也能随便过就是了。

## AC Code

```cpp
#include<bits/stdc++.h>
//#define int long long
#define pii pair<int , int>
using namespace std ; 

bool opt = 0 ;
namespace IN{
    #define getc() (p1==p2&&(p2=(p1=buf)+inbuf->sgetn(buf,1000000),p1==p2)?EOF:*p1++)
    char buf[1000000],*p1,*p2;
    template<typename T>inline bool read(T &x) {
        static std::streambuf *inbuf=cin.rdbuf();
        x=0;
        register int f=0,flag=false;
        register char ch=getc();
        while(!isdigit(ch)){
            if (ch=='-') f=1;
            ch=getc();
        }
        if(isdigit(ch)) x=x*10+ch-'0',ch=getc(),flag=true;
        while(isdigit(ch)) {
            x=x*10+ch-48;
            ch=getc();
        }
        x=f?-x:x;
        return flag;
    }
    template<typename T,typename ...Args>inline bool read(T& a,Args& ...args) {
       return read(a)&&read(args...);
    }
    #undef getc
}

namespace OUT{
    template<typename T>inline void put(T x){
        static std::streambuf *outbuf=cout.rdbuf();
        static char stack[21];
        static int top=0;
        if(x<0){
            outbuf->sputc('-');
            x=-x;
        }
        if(!x){
            outbuf->sputc('0');
            outbuf->sputc('\n');
            return;
        }
        while(x){
            stack[++top]=x%10+'0';
            x/=10;
        }
        while(top){
            outbuf->sputc(stack[top]);
            --top;
        }
        outbuf->sputc('\n');
    }
    inline void putc(const char ch){
        static std::streambuf *outbuf=cout.rdbuf();
        outbuf->sputc(ch);
    }
    inline void putstr(string s){
        for(register int i=0;i<s.length();i++) putc(s[i]);
    }
    template<typename T>inline void put(const char ch,T x){
        static std::streambuf *outbuf=cout.rdbuf();
        static char stack[21];
        static int top = 0;
        if(x<0){
            outbuf->sputc('-');
            x=-x;
        }
        if(!x){
            outbuf->sputc('0');
            outbuf->sputc(ch);
            return;
        }
        while(x){
            stack[++top]=x%10+'0';
            x/=10;
        }
        while(top){
            outbuf->sputc(stack[top]);
            --top;
        }
        outbuf->sputc(ch);
    }
    template<typename T,typename ...Args> inline void put(T a,Args ...args){
        put(a);put(args...);
    }
    template<typename T,typename ...Args> inline void put(const char ch,T a,Args ...args){
        put(ch,a);put(ch,args...);
    }
}
using namespace IN;
using namespace OUT;


const int MAXN = 2e5 + 7 ;
int a[MAXN] ;
mt19937 mt(time(0)) ;
int val[MAXN] , ls[MAXN] , rs[MAXN] , add[MAXN] , fa[MAXN] , pri[MAXN] , last ;
int root = 0 ;
int NewNode(int w) {
	val[++last] = w ;
	pri[last] = mt() ;
	return last ;
}

void push_down(int u) {
	if (!add[u])	return ;
	if (ls[u]) {
		val[ls[u]] += add[u] ;
		add[ls[u]] += add[u] ;
	}
	if (rs[u]) {
		val[rs[u]] += add[u] ;
		add[rs[u]] += add[u] ;
	}
	
	add[u] = 0 ;
	return ;
}

void push_up(int u) {
	fa[u] = 0 ;
	if (ls[u])	fa[ls[u]] = u ;
	if (rs[u])	fa[rs[u]] = u ;
	return ;
}

int merge(int u , int v) {
	if (!u or !v)	return u + v ;
	
	if (pri[u] < pri[v]) {
		push_down(u) ;
		rs[u] = merge(rs[u] , v) ;
		push_up(u) ;
		return u ;
	}
	else {
		push_down(v) ;
		ls[v] = merge(u , ls[v]) ;
		push_up(v) ;
		return v ;
	}
}

void split(int u , int w , int& rt1 , int& rt2) {
	if (!u) {
		rt1 = rt2 = 0 ;
		return ;
	}
	
	push_down(u) ;
	if (val[u] < w or val[u] == w) {
		rt1 = u ;
		split(rs[u] , w , rs[u] , rt2) ;
	}
	else {
		rt2 = u ;
		split(ls[u] , w , rt1 , ls[u]) ;
	}
	
	push_up(u) ;
}

void split2(int u , int w , int& rt1 , int& rt2) {
	if (!u) {
		rt1 = rt2 = 0 ;
		return ;
	}
	
	push_down(u) ;
	
	if (val[u] < w or (val[u] == w and (opt ^= 1))) {
		rt1 = u ;
		split2(rs[u] , w , rs[u] , rt2) ;
	}
	else {
		rt2 = u ;
		split2(ls[u] , w , rt1 , ls[u]) ;
	}
	
	push_up(u) ;
}

void insert(int x , int& u) {
	if (!u)
		u = NewNode(x) ;
	int root1 , root2 , root3 ;
	split2(root , x - 1 , root1 , root2) ;
	split2(root2 , x , root2 , root3) ;
	root2 = merge(root2 , u) ;
	root1 = merge(root1 , root2) ;
	root = merge(root1 , root3) ;
	return ; 
}

int num[MAXN] ;
int l[MAXN] , r[MAXN] , x[MAXN] ;
vector<int> ques[MAXN] ;
vector<pii> query[MAXN] ;

int merge2(int u , int v) {
	if (!u or !v)	return u + v ;
	if (pri[u] > pri[v])	swap(u , v) ;
	
	push_down(u) ;
	
	int rt1 , rt2 ;
	split2(v , val[u] , rt1 , rt2) ;
	ls[u] = merge2(ls[u] , rt1) ;
	rs[u] = merge2(rs[u] , rt2) ;
	push_up(u) ;
	return u ;
}

int ans[MAXN] ;
signed main() {
//	freopen("P10284_3.in" , "r" , stdin) ; 
	
	ios::sync_with_stdio(0) ;
	cin.tie(0) ;
	cout.tie(0) ;
	
	int n ;
	read(n) ;
	for (int i = 1 ; i <= n ; i ++) {
		read(a[i]) ;
	}
	
	int q ;
	read(q) ;
	for (int i = 1 ; i <= q ; i ++) {
		read(l[i] , r[i] , x[i]) ;
		ques[l[i]].push_back(i) ;
	}
	
	for (int i = 1 ; i <= n ; i ++) {
		for (auto z : ques[i]) {
			int u = 0 ;
			insert(x[z] , u) ;
			query[r[z]].push_back({u , z}) ;
		}
		
		int rt1 , rt2 , rt3 , rt4 , rt5 , rt6 ;
		split(root , -2 * a[i] , rt1 , rt2) ;
		split(rt2 , -a[i] , rt2 , rt3) ;
		split(rt3 , 0 , rt3 , rt4) ;
		split(rt4 , a[i] , rt4 , rt5) ;
		split(rt5 , 2 * a[i] , rt5 , rt6) ;
		
		if (rt3 != 0) {
			val[rt3] += a[i] ;
			add[rt3] += a[i] ;
		}
		
		if (rt4 != 0) {
			val[rt4] -= a[i] ;
			add[rt4] -= a[i] ;
		}
		
		rt3 = merge(rt4 , rt3) ;
		
		if (rt1 != 0) {
			val[rt1] += a[i] ;
			add[rt1] += a[i] ;
		}
		
		rt1 = merge(rt1 , rt3) ;
		
		if (rt6 != 0) {
			val[rt6] -= a[i] ;
			add[rt6] -= a[i] ;
		}
		
		rt1 = merge(rt1 , rt6) ;
		
		root = rt1 ;
		
		if (rt2 != 0) {
			val[rt2] += a[i] ;
			add[rt2] += a[i] ;
		}
		
		if (rt5 != 0) {
			val[rt5] -= a[i] ;
			add[rt5] -= a[i] ;
		}
		
		root = merge2(root , rt2) ;
		root = merge2(root , rt5) ;
		
		for (auto z : query[i]) {
			int u = z.first , d = z.second ;
			
			int cnt = val[u] ; 
			int now = u ;
			while (now != 0) {
				now = fa[now] ;
				cnt += add[now] ;
			}
			
			ans[d] = cnt ;
		}
	}
	
	for (int i = 1 ; i <= q ; i ++) {
		put(ans[i]) ;
	}
	
	return 0 ;
}

```
