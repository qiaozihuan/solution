[题目传送门](https://www.luogu.com.cn/problem/P3588)
## 题意
给出一个长度为 $n$ 的数列的一部分和一些大小关系（就是在区间 $l$ 到 $r$ 里，给 $k$ 个下标，这些下标上的数比区间其它数都大），并且每个数都在 $1$ 到 $10^9$ 之间，求出这个序列，或判断无解。
## 分析
首先我们可以先想到差分约束来求，但是时，空复杂度都会炸，为什么会炸呢，因为一个区间里每个 $x$ 都连了相同的很多个数，所以复杂度就炸了，对于相同的区间里的 $x$，我们可以拉一个中转点来降低时空复杂度，但是依然会炸，这时我们再看看 $\sum k$ 的范围，发现 $\sum k \leq 3 \times 10^5$，十分小，所以我们就可以用线段树优化建图来过这题，单次时间复杂度  $\log n$ 级别。
## 做法
将每段区间分成 $k$ 段向中转点连线，再向每个 $x$ 连线，再用拓扑排序 DP 来做，和 Dijkstra 算法差不多，如果跑完了都还有点没被遍历，就说明无解。
## 代码
```cpp
#include<bits/stdc++.h>
#define N 100005
#define ls (xu<<1)
#define rs (xu<<1|1)
#define mid ((l+r)>>1)

using namespace std;

//#define DEBUG 1  // 调试开关
struct IO {
#define MAXSIZE (1 << 20)
#define isdigit(x) (x >= '0' && x <= '9')
  char buf[MAXSIZE], *p1, *p2;
  char pbuf[MAXSIZE], *pp;
#if DEBUG
#else
  IO() : p1(buf), p2(buf), pp(pbuf) {}

  ~IO() { fwrite(pbuf, 1, pp - pbuf, stdout); }
#endif
  char gc() {
#if DEBUG  // 调试，可显示字符
    return getchar();
#endif
    if (p1 == p2) p2 = (p1 = buf) + fread(buf, 1, MAXSIZE, stdin);
    return p1 == p2 ? ' ' : *p1++;
  }
  bool blank(char ch) {
    return ch == ' ' || ch == '\n' || ch == '\r' || ch == '\t';
  }
  template <class T>
  void read(T &x) {
    double tmp = 1;
    bool sign = 0;
    x = 0;
    char ch = gc();
    for (; !isdigit(ch); ch = gc())
      if (ch == '-') sign = 1;
    for (; isdigit(ch); ch = gc()) x = x * 10 + (ch - '0');
    if (ch == '.')
      for (ch = gc(); isdigit(ch); ch = gc())
        tmp /= 10.0, x += tmp * (ch - '0');
    if (sign) x = -x;
  }
  void read(char *s) {
    char ch = gc();
    for (; blank(ch); ch = gc());
    for (; !blank(ch); ch = gc()) *s++ = ch;
    *s = 0;
  }
  void read(char &c) { for (c = gc(); blank(c); c = gc()); }
  void push(const char &c) {
#if DEBUG  // 调试，可显示字符
    putchar(c);
#else
    if (pp - pbuf == MAXSIZE) fwrite(pbuf, 1, MAXSIZE, stdout), pp = pbuf;
    *pp++ = c;
#endif
  }

  template <class T>
  void write(T x) {
    if (x < 0) x = -x, push('-');  // 负数输出
    static T sta[35];
    T top = 0;
    do {
      sta[top++] = x % 10, x /= 10;
    } while (x);
    while (top) push(sta[--top] + '0');
  }
  void write_s(string S_tr){
  	string::iterator it=S_tr.begin();
  	while(it!=S_tr.end())push(*it),++it;
  }

  template <class T>
  void write(T x, char lastChar) {
    write(x), push(lastChar);
  }
} io;

struct jie{int to,net,w;}e[N*75];
int hed[N*5],W=1;
int id[N],dis[N*5],du[N*5],vis[N*5],cctv[N*5];
int n,s,m,cnt,pre;
void _add(int a1,int b1,int c1){
	e[W]=(jie){b1,hed[a1],c1},hed[a1]=W++,du[b1]++;
	return;
}
void build(int l,int r,int xu){
	if(l==r){id[l]=xu; cnt=max(xu,cnt); return;}
	build(l,mid,ls),build(mid+1,r,rs);
	_add(xu,ls,0),_add(xu,rs,0); return;
}
void ADD(int aa,int L,int R,int l,int r,int xu){
	if(L<=l&&r<=R){_add(aa,xu,0); return;}
	if(L<=mid)ADD(aa,L,R,l,mid,ls);
	if(R>mid)ADD(aa,L,R,mid+1,r,rs);
	return;
}
queue<int> q;
void topu(){
	for(int i=1;i<=cnt;i++){
		if(!cctv[i])dis[i]=1e9;
		else dis[i]=cctv[i];
		if(du[i]==0)q.push(i);
	}
	while(!q.empty()){
		int now=q.front();
		q.pop(),vis[now]=1;
		for(int j=hed[now];j;j=e[j].net){
			int y=e[j].to,d=e[j].w;
			dis[y]=min(dis[now]+d,dis[y]);
			if(cctv[y]&&dis[y]<cctv[y]){
				io.write_s("NIE"),exit(0);
			}
			du[y]--;
			if(!du[y])q.push(y);
		}
	}
	for(int i=1;i<=cnt;i++)if(!vis[i]||dis[i]<1){
		io.write_s("NIE"),exit(0);
	}
	return;
}

int main(){
	io.read(n),io.read(s),io.read(m);
	build(1,n,1);
	for(int i=1,p,o;i<=s;i++){
		io.read(p),io.read(o),cctv[id[p]]=o;
	}
	for(int i=1,l,r,k;i<=m;i++){
		io.read(l),io.read(r),io.read(k);
		cnt++,pre=l;
		for(int j=1,x;j<=k;j++){
			io.read(x);
			_add(id[x],cnt,-1);
			if(x>pre)ADD(cnt,pre,x-1,1,n,1);
			pre=x+1;
		}
		if(pre<=r)ADD(cnt,pre,r,1,n,1);
	}
	topu();
	io.write_s("TAK\n");
	for(int i=1;i<=n;i++){
		if(!cctv[id[i]])io.write(dis[id[i]],' ');
		else io.write(cctv[id[i]],' ');
	}
	return 0;
}
``````
