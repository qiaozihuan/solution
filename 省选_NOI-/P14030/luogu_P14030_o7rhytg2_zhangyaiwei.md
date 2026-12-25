我说这其实是一道DP题有没有懂的

### 题意简述

给定长度为 $n$ 的权值序列 $a_i$，要求构造一个长为 $n$ 的排列 $p_i$，使得按如下方法得到的图的边权和最大：

> 对于一个点 $i$，向所有 $j<i$ 且 $p_j>p_i$ 的点连一条边权为 $a_i$ 的无向边。

且要求图连通。

### 解题思路

考虑常用的插入构造刻画排列，但是有一个问题，要求最大化的值与 $p_i$ 的相对关系有关，而又与绝对的位置 $i$ 对应权值 $a_i$ 相关。这显然无法使用插入刻画，考虑将位置与权值对调，也即对 $p$ 求一下逆。

然后手画一下可以发现，转化后的问题相当于将原权值序列进行某种排序，此时 $a_i$ 的系数是在当前插入位置右侧，且在原序列中位置更小的数的个数。

::::info[结合样例解释]
对于样例中的第三组数据，在按照 $p_i=[3,5,2,1,4]$ 排完序之后的权值数组如下（下标表示在原数组中的位置）

$$\begin{bmatrix}
   3_{(4)} & 2_{(3)} & 1_{(1)} & -2_{(5)} & -1_{(2)}
\end{bmatrix}$$

按照新的方法算贡献，得到

$$
3\times3+2\times2+1\times0+(-2)\times1+(-1)\times0=11
$$

符合样例
::::

现在就可以考虑插入了，由于题目要求连通，于是设 $f_{i,j}$ 表示将原权值数组位置 $1\sim i$ 的数全部插入后，形成了 $j$ 个连通块的最大边权和。

考虑当前形成了若干个连通块，此时加入一个新的点，这个点产生了边，但是又没有使整个图连通，此时一定不优。因为这意味着还需要另一个点的加入来使图连通，当前多连或少连若干条边不会影响最终能否连通，只会影响当前权值和，因此只会取到几个极端：

1. 放在最右边，不产生任何边，单独构成一个新连通块。
2. 放在最左边，整个图变成一个连通块（$a_i\ge0$）。
3. 放在最左侧连通块的最右边的点的左侧，整个图变成一个连通块（$a_i\lt0$）。

所以图始终是一个大连通块加上若干单点的形式，于是设计出转移：

$$f_{i,j}=\begin{cases}
   f_{i-1,j-1} &\text{if } j>1 \\
   \max_k f_{i-1,k}+(i-1)a_i &\text{if } j=1 \text{ 且 } a_i\ge0\\
\max_k f_{i-1,k}+ka_i &\text{if } j=1 \text{ 且 } a_i\lt0\\
\end{cases}$$

发现第二维和转移一实际上只起到了一个偏移的作用，可以直接优化掉，于是重新设 $f_i$ 表示将原数组 $1\sim i$ 的数全部插入后，整张图连通的最大边权和。两个状态 $i,j$ 之间的点视作放到了最右边，得到转移：

$$f_i=\begin{cases}
   \max_{j=1}^{i-1} f_{j}+(i-1)a_i &\text{if }  a_i\ge0\\
\max_{j=1}^{i-1} f_{j}+(i-j)a_i &\text{if }  a_i\lt0\\
\end{cases}$$

注意到 $a_i\ge0$ 的情况十分好维护，而另一种是极其标准的斜率优化形式，由于 $a_i$ 没有单调性，因此需要凸包上二分。

然后输出答案也非常简单，考虑存储每个状态的决策点，用一个双端队列模拟得到答案的逆排列，最后再求一遍逆就得到了答案。

> 时间复杂度 $\mathcal O(\sum n\log n)$

::::info[代码]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
// #define LOCAL
namespace IO{
	char *p1,*p2,*p3,buf[100000],buf2[100000];
	#ifndef LOCAL
		#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,100000,stdin),p1==p2)?EOF:*p1++)
		#define flush() (fwrite(buf2,1,p3-buf2,stdout),p3=buf2)
		#define putchar(ch) (p3==buf2+100000&&flush(),*p3++=(ch))
		struct Manager{
			Manager(){p3=buf2;}
			~Manager(){flush();}
		}_;
	#endif
	template<typename T>
	inline void read(T &x){
		int f=1,ch=getchar();x=0;
		while(ch!=EOF&&!isdigit(ch)){
			if(ch=='-') f=-f;
			ch=getchar();
		}
		while(isdigit(ch)){
			x=(x<<3)+(x<<1)+ch-'0';
			ch=getchar();
		}
		x*=f;
	}
	inline void read(char &ch){
		ch=getchar();
	}
	inline void read(char* s){
		int ch=getchar();
		while(ch!=EOF&&isspace(ch)) ch=getchar();
		while(ch!=EOF&&!isspace(ch)){
			*s++=(char)ch;
			ch=getchar();
		}
		*s='\0';
	}
	template<typename T>
	inline void write(T x){
		if(x<0) putchar('-'),x=-x;
		if(x>9) write(x/10);
		putchar(x%10+'0');
	}
	inline void write(char ch){
		putchar(ch);
	}
	inline void write(const char* s){
		while(*s) putchar(*s++);
	}
	inline void write(char* s){
		while(*s) putchar(*s++);
	}
	template<typename T>
	inline void writeln(T x){
		write(x),putchar('\n');
	}
	template<typename T,typename... Args>
	inline void read(T &&x,Args&&... args){
		read(x),read(std::forward<Args>(args)...);
	}
	template<typename T,typename... Args>
	inline void write(T x,Args... args){
		write(x),putchar(' '),write(args...);
	}
	template<typename T,typename... Args>
	inline void writeln(T x,Args... args){
		write(x),putchar(' '),writeln(args...);
	}
}using namespace IO;
constexpr int N=200005,INF=LLONG_MAX;
int T,n,top,a[N],id[N],f[N],lst[N],stk[N],ans[N];
deque<int> rans;
bool typ[N];
void Dfs(int p){
	if(p==1) return rans.push_back(1);
	Dfs(lst[p]);
	if(typ[p]){
		for(int i=lst[p]+1;i<p;i++){
			rans.push_back(i);
		}
		rans.push_front(p);
	}else{
		int tp=rans.back();
		rans.pop_back();
		rans.push_back(p);
		rans.push_back(tp);
		for(int i=lst[p]+1;i<p;i++){
			rans.push_back(i);
		}
	}
}
signed main(){
	read(T);
	while(T--){
		read(n);
		for(int i=1;i<=n;i++){
			read(a[i]);
			id[i]=i;
		}
		stk[++(top=0)]=1;
		f[1]=0;
		for(int i=2,mxF=1;i<=n;i++){
			int l=1,r=top;
			while(l<r){
				int mid=(l+r)>>1;
				if(f[stk[mid+1]]-f[stk[mid]]>=a[i]*(stk[mid+1]-stk[mid])) l=mid+1;
				else r=mid;
			}
			int f1=f[stk[l]]+(i-stk[l])*a[i],f2=f[mxF]+(i-1)*a[i];
			if(a[i]<0) f[i]=f1,lst[i]=stk[l],typ[i]=false;
			else f[i]=f2,lst[i]=mxF,typ[i]=true;
			while(top>1){
				int tp1=stk[top],tp2=stk[top-1];
				if((__int128)(f[tp1]-f[tp2])*(i-tp1)<=(__int128)(f[i]-f[tp1])*(tp1-tp2)){
					--top;
				}else break;
			}
			if(f[i]>f[mxF]) mxF=i;
			stk[++top]=i;
		}
		writeln(f[n]);
		Dfs(n);
		for(int i=1;i<=n;i++){
			ans[rans.front()]=i;
			rans.pop_front();
		}
		for(int i=1;i<=n;i++){
			write(ans[i],"");
		}
        write('\n');
	}
}
```

::::

### 优化

其实优化还没有到头，现在复杂度的瓶颈在于凸包上二分，需要二分的原因是这似乎只是一个一般形式的 $x$ 单增而斜率 $k$ 无单调性的斜优。

但是真的是吗？其实这个转移还有一个很强的性质，即当前点和决策点之间的斜率恰好为在凸包上查询的斜率，都为 $a_i$。手模一下会发现，由于决策点右侧的斜率都 $\le a_i$，所以是一定会在维护凸包的过程中弹出的。所以我们可以直接弹栈找决策点，然后从栈顶转移，最后直接入栈即可。

由此我们还能知道栈顶点 $t$ 和栈中第二个点之间的斜率就是 $a_t$，实际上甚至不需要维护凸包，直接维护关于 $a_i$ 的单调栈即可。

> 时间复杂度 $\mathcal O(n)$

::::info[代码]
```cpp
#include<bits/stdc++.h>
// #define int long long
using namespace std;
// #define LOCAL
namespace IO{
	char *p1,*p2,*p3,buf[100000],buf2[100000];
	#ifndef LOCAL
		#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,100000,stdin),p1==p2)?EOF:*p1++)
		#define flush() (fwrite(buf2,1,p3-buf2,stdout),p3=buf2)
		#define putchar(ch) (p3==buf2+100000&&flush(),*p3++=(ch))
		struct Manager{
			Manager(){p3=buf2;}
			~Manager(){flush();}
		}_;
	#endif
	template<typename T>
	inline void read(T &x){
		int f=1,ch=getchar();x=0;
		while(ch!=EOF&&!isdigit(ch)){
			if(ch=='-') f=-f;
			ch=getchar();
		}
		while(isdigit(ch)){
			x=(x<<3)+(x<<1)+ch-'0';
			ch=getchar();
		}
		x*=f;
	}
	inline void read(char &ch){
		ch=getchar();
	}
	inline void read(char* s){
		int ch=getchar();
		while(ch!=EOF&&isspace(ch)) ch=getchar();
		while(ch!=EOF&&!isspace(ch)){
			*s++=(char)ch;
			ch=getchar();
		}
		*s='\0';
	}
	template<typename T>
	inline void write(T x){
		x<0?x=-x,putchar('-'):0;static short Stack[50],top(0);
		do Stack[++top]=x%10,x/=10;while(x);
		while(top) putchar(Stack[top--]|48);
	}
	inline void write(char ch){
		putchar(ch);
	}
	inline void write(const char* s){
		while(*s) putchar(*s++);
	}
	inline void write(char* s){
		while(*s) putchar(*s++);
	}
	template<typename T>
	inline void writeln(T x){
		write(x),putchar('\n');
	}
	template<typename T,typename... Args>
	inline void read(T &&x,Args&&... args){
		read(x),read(std::forward<Args>(args)...);
	}
	template<typename T,typename... Args>
	inline void write(T x,Args... args){
		write(x),putchar(' '),write(args...);
	}
	template<typename T,typename... Args>
	inline void writeln(T x,Args... args){
		write(x),putchar(' '),writeln(args...);
	}
}using namespace IO;
constexpr int N=200005;
int T,n,top,head,tail,a[N],id[N],lst[N],stk[N],ans[N],dque[2*N];
long long f[N];
bitset<N> typ;
inline void push_back(int x){
    dque[++tail]=x;
}
inline void push_front(int x){
    dque[head--]=x;
}
inline void pop_back(){--tail;}
inline void pop_front(){++head;}
inline int back(){
    return dque[tail];
}
inline int front(){
    return dque[head+1];
}
signed main(){
	read(T);
	while(T--){
		read(n);
		for(int i=1;i<=n;i++){
			read(a[i]);
			id[i]=i;
		}
		stk[++(top=0)]=1;
		f[1]=0;
		for(int i=2,mxF=1;i<=n;i++){
			while(top>1&&a[stk[top]]<=a[i]) --top;
			if(a[i]<0) f[i]=f[stk[top]]+(i-stk[top])*1ll*a[i],lst[i]=stk[top],typ[i]=false;
			else f[i]=f[mxF]+(i-1)*1ll*a[i],lst[i]=mxF,typ[i]=true;
			if(f[i]>f[mxF]) mxF=i;
			stk[++top]=i;
		}
		writeln(f[n]);
		top=0;
        int P=n;
        while(P!=1){
            stk[++top]=P;
            P=lst[P];
        }
        head=tail=N;
        push_back(1);
        for(int i=top;i;i--){
            int p=stk[i];
            if(typ[p]){
                for(int j=lst[p]+1;j<p;j++){
                    push_back(j);
                }
                push_front(p);
            }else{
                push_back(p);
                swap(dque[tail-1],dque[tail]);
                for(int j=lst[p]+1;j<p;j++){
                    push_back(j);
                }
            }
        }
        for(int i=1;i<=n;i++){
            ans[front()]=i;
            pop_front();
        }
		for(int i=1;i<=n;i++){
			write(ans[i]);
			write(' ');
		}
		write('\n');
	}
}
```

::::

### 从DP回到构造

现在我们的时间复杂度已经和构造媲美了，但是转移的常数仍然偏大，众所周知，打不过就加入，让我们尝试着由DP推出构造。

第一步肯定从 $a_i\ge0$（称作非负位置）的情况入手，毕竟这种情况的转移十分简单，也很容易可以分析出来，这种位置的决策点一定是上一个非负位置（若无即为 $0$），毕竟其余情况只会产生负贡献，一定不优。因此在最后一个非负位置之前的答案是可以确定的——非负位置一直往左侧加，其余一直往右侧加。

对于最后一段 $a_i<0$ 其实已经没有什么优化的点了，不过我们不需要记录决策点了，从上一节讲的很容易推出最后单调栈内剩下的即为决策点序列。

然后你就会发现把这个映射回需要求的排列就是贪心分析出来的构造方案，所以这两个东西本质相同。

::::info[代码]
```cpp
#include<bits/stdc++.h>
// #define int long long
using namespace std;
// #define LOCAL
namespace IO{
	char *p1,*p2,*p3,buf[100000],buf2[100000];
	#ifndef LOCAL
		#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,100000,stdin),p1==p2)?EOF:*p1++)
		#define flush() (fwrite(buf2,1,p3-buf2,stdout),p3=buf2)
		#define putchar(ch) (p3==buf2+100000&&flush(),*p3++=(ch))
		struct Manager{
			Manager(){p3=buf2;}
			~Manager(){flush();}
		}_;
	#endif
	template<typename T>
	inline void read(T &x){
		int f=1,ch=getchar();x=0;
		while(ch!=EOF&&!isdigit(ch)){
			if(ch=='-') f=-f;
			ch=getchar();
		}
		while(isdigit(ch)){
			x=(x<<3)+(x<<1)+ch-'0';
			ch=getchar();
		}
		x*=f;
	}
	inline void read(char &ch){
		ch=getchar();
	}
	inline void read(char* s){
		int ch=getchar();
		while(ch!=EOF&&isspace(ch)) ch=getchar();
		while(ch!=EOF&&!isspace(ch)){
			*s++=(char)ch;
			ch=getchar();
		}
		*s='\0';
	}
	template<typename T>
	inline void write(T x){
		x<0?x=-x,putchar('-'):0;static short Stack[50],top(0);
		do Stack[++top]=x%10,x/=10;while(x);
		while(top) putchar(Stack[top--]|48);
	}
	inline void write(char ch){
		putchar(ch);
	}
	inline void write(const char* s){
		while(*s) putchar(*s++);
	}
	inline void write(char* s){
		while(*s) putchar(*s++);
	}
	template<typename T>
	inline void writeln(T x){
		write(x),putchar('\n');
	}
	template<typename T,typename... Args>
	inline void read(T &&x,Args&&... args){
		read(x),read(std::forward<Args>(args)...);
	}
	template<typename T,typename... Args>
	inline void write(T x,Args... args){
		write(x),putchar(' '),write(args...);
	}
	template<typename T,typename... Args>
	inline void writeln(T x,Args... args){
		write(x),putchar(' '),writeln(args...);
	}
}using namespace IO;
constexpr int N=200005;
int T,n,top,cnt,pos,head,tail,a[N],stk[N],ans[N],rans[N];
long long anss;
signed main(){
	read(T);
	while(T--){
		read(n);
        pos=cnt=top=anss=0;
		for(int i=1;i<=n;i++){
			read(a[i]);
			if(a[i]>=0){
                anss+=(i-1)*1ll*a[i];
                pos=i,++cnt;
            }
		}
        if(pos) stk[++top]=pos;
		for(int i=pos+1;i<=n;i++){
			while(top>1&&a[stk[top]]<=a[i]) --top;
			stk[++top]=i;
		}
        for(int i=1,l=cnt,r=cnt;i<=pos;i++){
            if(a[i]>=0) rans[l--]=i;
            else rans[++r]=i;
        }
        for(int i=1,j=pos;i<=top;i++){
            int p=stk[i];
            if(p<=pos) continue;
            if(i>1) anss+=(p-stk[i-1])*1ll*a[p];
            rans[++j]=p;
            if(j>1) swap(rans[j],rans[j-1]);
            for(int k=stk[i-1]+1;k<p;k++){
                rans[++j]=k;
            }
        }
		writeln(anss);
        for(int i=1;i<=n;i++){
            ans[rans[i]]=i;
        }
		for(int i=1;i<=n;i++){
			write(ans[i]);
			write(' ');
		}
		write('\n');
	}
}
```

::::
