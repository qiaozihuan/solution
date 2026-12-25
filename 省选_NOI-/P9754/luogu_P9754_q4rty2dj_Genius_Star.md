### 思路；

~~题意懒的敲了……~~

#### 操作 1：

**注意：在结构体内，如果有结构体成员，应该按照其成员最大内存对齐。~~我考场这个错误，65pts 直接就没了~~**

定义一个结构体，有 $cnt_i$ 个成员，第 $j$ 个成员的类型为 $s_{i,j}$，名称为 $k_{i,j}$，输出该结构体的大小和对齐要求。

很明显，有一个性质，定义 $size_i$ 为结构体 $i$ 的大小，只要确定了起始位置 $now$，放置 $i$ 号结构体，那么在 $now \sim now+size_i+1$ 之间肯定就是其地址所在范围。

从初始地址 $x=0$ 开始，设第 $j$ 个成员的对齐要求为 $t_j$，长度为 $d_j$，如果 $x \bmod t_j=0$，那么可以直接放置，则当前成员结束位置为 $x+d_j-1$，将 $x \to x+d_j$；

否则需要对齐，找到下一个 $t_j$ 的倍数为 $\lceil \frac{x}{t_j} \rceil \times t_j$，那么起始元素位置为 $\lceil \frac{x}{t_j} \rceil \times t_j$，结束位置为 $\lceil \frac{x}{t_j} \rceil \times t_j+d_j-1$，将 $x \to \lceil \frac{x}{t_j} \rceil \times t_j +d_j$。

这样可以 $O(cnt_i)$ 求出大小和对齐要求。

这里同时预处理一下 $l_{i,j}$ 和 $r_{i,j}$，表示第 $i$ 个结构体的第 $j$ 个成员的初始位置和结束位置，对于后面的操作需要使用。

#### 操作 2：

定义一个变量，输出这个变量的初始存储地址。

这里最好想，定义 $now$ 为当前内存大小，初始为 $0$。

设我们新定义的变量对齐要求为 $t$，大小为 $d$，那么和之前操作 $1$ 一样，看一下是否对齐即可。

然后设 $L_i,R_i$ 为第 $i$ 个定义的变量初始地址和结束地址，$S_i$ 为其名称，同样后面操作需要使用。

时间复杂度：$O(\log n)$，需要用 map 找一下当前这个变量是哪个操作 $1$ 定义的结构体或者基本类型。

#### 操作 3：

访问某个元素，输出这个元素的起始地址。

这里涉及到了一个嵌套，我们先把第 $1$ 个 ``.`` 号（没 ``.`` 号的话特判一下，是基本类型）之前的字符串提取出来，这肯定是之前操作 $2$ 定义的变量。

找到这个新定义的变量，设为 $l$（且是第 $i$ 个定义的变量），答案为 $p$（初始肯定设为 $L_i$），这肯定是一个结构体，然后将第 $2$ 个 ``.`` 号到第 $1$ 个 ``.`` 号之间的字符串提取出来，这肯定是结构体 $l$ 的成员，找到这个成员，设这个成员为 $k$，那么需要将 $d \to d+l_k$，一直重复到读取了全部的字符为止，输出我们的 $d$ 即可。

时间复杂度为 $O(n^2)$，用一个 map 进行维护的话复杂度可以优化到 $O(n \log n)$。

#### 操作 4：

给定一个地址 $x$，按照操作 $3$ 输入的格式输出在这个地址上的基本元素，没有的话输出 ``ERR``。

按照和操作 $3$ 类似的思路，找到一个定义的变量 $i$，使得 $L_i \le x \le R_i$（即在这个变量的地址之中），然后将 $x \to x-L_i$，没有的话直接输出 ``ERR``。

然后在这个变量中，依次遍历每一个成员，找到满足 $l_j \le x \le r_j$ 的 $j$（即在这个成员的地址范围中），然后在将 $x \to x-l_j$（再次缩小地址范围），一直执行到当前 $j$ 这个成员是一个基础变量为止。

最后在这样迭代的时候依次输出路径中变量的名称即可。

时间复杂度为 $O(n^2)$，用二分优化的话可以优化到 $O(n \log n)$。

**该代码目前跑了 98ms，写了 225 行。**

### 完整代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll N=105;
inline ll read(){
    ll x=0,f=1;
    char c=getchar();
    while(c<'0'||c>'9'){
        if(c=='-')
          f=-1;
        c=getchar();
    }
    while(c>='0'&&c<='9'){
        x=(x<<1)+(x<<3)+(c^48);
        c=getchar();
    }
    return x*f;
}
inline void write(ll x){
	if(x<0){
		putchar('-');
		x=-x;
	}
	if(x>9)
	  write(x/10);
	putchar(x%10+'0');
}
class Struct{
public:
	ll cnt=0,Max=0,size=0;
	bool f[N];
	string s[N],k[N];
	ll l[N];
	ll r[N];
	map<string,ll> p;
}a[N];
struct Node{
	ll x;
	ll l,r;
	string s;
}b[N];
ll T,n,cnt=0,l=0,now=0,ask=0,op;
string s,x,y;
map<string,ll> JG,JC,DY;
void init(){
	JC["byte"]=1;
	JC["short"]=2;
	JC["int"]=4;
	JC["long"]=8;
}
ll solve(ll l,ll x){
	for(ll i=1;i<=a[l].cnt;i++){
		if(a[l].f[i]){
			ll s=JG[a[l].s[i]];
			ll t=a[s].size,d=a[s].Max;
			if(x%d==0){
				a[cnt].l[i]=x;
				x+=t;
			}
			else{
				a[cnt].l[i]=((x+d-1)/d)*d;
				x=((x+d-1)/d)*d+t;
			}
		}
		else{
			ll t=JC[a[l].s[i]];
			if(x%t==0){
				a[cnt].l[i]=x;
				x+=t;
			}
			else{
				a[cnt].l[i]=((x+t-1)/t)*t;
				x=((x+t-1)/t)*t+t;
			}
		}
		a[cnt].r[i]=x-1;
	}
	if(x%a[l].Max!=0)
	  x=((x+a[l].Max-1)/a[l].Max)*a[l].Max;
	return x;
}
void Add(ll A,ll B,ll C){
	b[++l]={A,B,C,y};
}
void solve1(){
	ll l=0,v=x.size(),d;
	bool f=0;
	s="";
	for(ll i=0;i<v;i++){
		if(x[i]=='.'||i==(v-1)){
			if(i==(v-1))
			  s+=x[i];
			if(!f){
				ll t=DY[s];
				d=b[t].l;
				if(i==(v-1)){
					printf("%lld\n",d);
					return ;
				}
				else
				  l=b[t].x;
				f=1;
			}
			else{
				ll t=a[l].p[s];
				if(i==(v-1)){
					printf("%lld\n",d+a[l].l[t]);
					return ;
				}
				else{
					d+=a[l].l[t];
					l=JG[a[l].s[t]];
				}
			}
			s="";
		}
		else
		  s+=x[i];
	}
}
void solve2(ll x){
	string s;
	for(ll i=1;i<=l;i++){
		if(x>=b[i].l&&x<=b[i].r){
			if(b[i].x<0)
			  printf("%s\n",b[i].s.c_str());
			else{
				ll k=b[i].x;
				x-=b[i].l;
				s+=b[i].s+".";
				while(1){
					bool f=1;
					for(ll i=1;i<=a[k].cnt;i++){
						if(x>=a[k].l[i]&&x<=a[k].r[i]){
							f=0;
							s+=a[k].k[i];
							if(!a[k].f[i]){
								printf("%s\n",s.c_str());
								return ;
							}
							s+=".";
							x-=a[k].l[i];
							k=JG[a[k].s[i]];
						}
					}
					if(f){
						puts("ERR");
						break;
					}
				}
			}
			return ;
		}
	}
	puts("ERR");
}
int main(){
//	freopen("A.in","r",stdin);
//	freopen("A.out","w",stdout);
	init();
	T=read();
	for(ll Y=1;Y<=T;Y++){
		op=read();
		if(op==1){
			cin>>s;
			n=read();
			++cnt;
			for(ll i=1;i<=n;i++){
				cin>>x>>y;
				++a[cnt].cnt;
				a[cnt].p[y]=i;
				a[cnt].k[i]=y;
				a[cnt].s[a[cnt].cnt]=x;
				if(JC[x])
				  a[cnt].Max=max(JC[x],a[cnt].Max);
				else{
					a[cnt].f[a[cnt].cnt]=1;
					a[cnt].Max=max(a[JG[x]].Max,a[cnt].Max);
				}
			}
			JG[s]=cnt;
			a[cnt].size=solve(cnt,0);
			printf("%lld %lld\n",a[cnt].size,a[cnt].Max);
		}
		else if(op==2){
			cin>>x>>y;
			if(JC[x]){
				ll t=JC[x];
				if(now%t==0){
					printf("%lld\n",now);
					Add(-t,now,now+t-1);
					now+=t;
				}
				else{
					printf("%lld\n",((now+t-1)/t)*t);
					Add(-t,((now+t-1)/t)*t,((now+t-1)/t)*t+t-1);
					now=((now+t-1)/t)*t+t;
				}
			}
			else{
				ll l=JG[x],t=a[l].size,d=a[l].Max;
				if(now%d==0){
					printf("%lld\n",now);
					Add(l,now,now+t-1);
					now+=t;
				}
				else{
					printf("%lld\n",((now+d-1)/d)*d);
					Add(l,((now+d-1)/d)*d,((now+d-1)/d)*d+t-1);
					now=((now+d-1)/d)*d+t;
				}
			}
			DY[y]=l;
		}
		else if(op==3){
			cin>>x;
			solve1();
		}
		else{
			ask=read();
			solve2(ask);
		}
	}
	return 0;
}
```
