### [P6972 [NEERC 2016] Kids Designing Kids](https://www.luogu.com.cn/problem/P6972)

爱真的需要勇气。

#### solution

操作本质是异或。相当于问能否把 $B,C$ 任意偏移一些位置后使得 $A\oplus B\oplus C=0$。

考虑将 $A,B,C$ 中的“前导 $0$”（全为 $0$ 的行或者列）删去。第一行中最靠前的 $1$ 的位置为 $(x_A,y_A),(x_B,y_B),(x_C,y_C)$（$C$ 为空就不存在）。结论是这三个点必有其中两个点的位置重叠。

感性证明：把三幅图按合法方案摆好，找出所有黑点中最靠上、同行最靠左的那个点 $P$，显然恰有两幅图在 $P$ 处为黑。因为 $P$ 前面没有黑点了，因此它必然是这两幅图各自的首个黑点。于是这两个首黑点重合。

枚举分别是哪两个点重叠，计算出 $A,B$ 的相对偏移量，暴力判断即可。用 bitset 可以做到 $O(\frac{nm}{w})$。

难点在于实现。

#### code

三种情况的判断本质相同所以 swap 一下就可以只写一次了！但是求的是 $B$ 相对于 $A$ 的偏移量所以算起来会比较繁琐。。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int maxn=2003;
int n1,m1,p1,q1,n2,m2,p2,q2,n0,m0;char ch;
bitset <maxn> a[maxn],b[maxn],c[maxn];
int X,Y,tx,ty;
inline void get(int &n,int &m,bitset<maxn> *o){
	cin>>n>>m;
	for(int i=1;i<=n;i++) for(int j=1;j<=m;j++) cin>>ch,o[i][j]=(ch=='*');
}
inline void deal(int &n,int &m,bitset<maxn> *o,int op){
	int up;
	for(up=1;up<=n;up++){
		bool fl=0;
		for(int j=1;j<=m;j++) fl|=o[up][j];
		if(fl) break;
	}up--;
	if(up>0){
		Y+=op*up;
		for(int i=1;i+up<=n;i++) for(int j=1;j<=m;j++) o[i][j]=o[i+up][j];
		for(int i=n-up+1;i<=n;i++) for(int j=1;j<=m;j++) o[i][j]=0;
		n-=up;
	}
	for(up=1;up<=m;up++){
		bool fl=0;
		for(int i=1;i<=n;i++) fl|=o[i][up];
		if(fl) break;
	}up--;
	if(up>0){
		X+=op*up;
		for(int i=1;i<=n;i++) for(int j=1;j+up<=m;j++) o[i][j]=o[i][j+up];
		for(int i=1;i<=n;i++) for(int j=m-up+1;j<=m;j++) o[i][j]=0;
		m-=up;
	}
}
bitset <maxn> qwq[maxn];
bool chk(int x,int y){//x右,y下 
	for(int i=1;i<maxn;i++) qwq[i].reset();
	int n,m;
	const int qx=min(x,0),qy=min(y,0);
	if(x<0&&y<0){
		n=max(n1-y,n2),m=max(m1-x,m2);
		for(int i=1;i+y<=0;i++) qwq[i]=b[i];
		for(int i=1-y;i+y<=n1||i<=n2;i++) qwq[i]=(a[i+y]<<(-x))^b[i];
	}
	else if(x<0&&y>=0){
		n=max(n2+y,n1),m=max(m1-x,m2);
		for(int i=1;i-y<=0;i++) qwq[i]=(a[i]<<(-x));
		for(int i=1+y;i<=n1||i-y<=n2;i++) qwq[i]=(a[i]<<(-x))^b[i-y];
	}
	else if(x>=0&&y<0){
		n=max(n1-y,n2),m=max(m2+x,m1);
		for(int i=1;i+y<=0;i++) qwq[i]=(b[i]<<x);
		for(int i=1-y;i+y<=n1||i<=n2;i++) qwq[i]=a[i+y]^(b[i]<<x);
	}
	else{
		n=max(n2+y,n1),m=max(m2+x,m1);
		for(int i=1;i-y<=0;i++) qwq[i]=a[i];
		for(int i=1+y;i<=n1||i-y<=n2;i++) qwq[i]=a[i]^(b[i-y]<<x);
	}
	if(!n0&&!m0){
		bool fl=0;
		for(int i=1;i<=n;i++) fl|=(qwq[i].count());
		tx=0,ty=0;
		return (!fl); 
	}
	else{
		int x=0,y=0,x0;
		for(y=1;y<=n;y++){
			if(!qwq[y].count()) continue;
			for(x=1;x<=m;x++) if(qwq[y][x]) break;
			break;
		}
		if(y>n) return 0;
		for(x0=1;x0<=m0;x0++) if(c[1][x0]) break;
		x-=x0,y--;
		tx=x+qx,ty=y+qy;
		for(int i=1;i<=n0||i+y<=n;i++){
			if((c[i]<<x)!=qwq[i+y]) return 0;
		}
		return 1;
	}
}
inline void getf(int &n,int &m,int &p,int &q,bitset<maxn> *o){
	for(p=1;p<=n;p++) for(q=1;q<=m;q++) if(o[p][q]) return;
}
void upd(){
	getf(n1,m1,p1,q1,a);
	getf(n2,m2,p2,q2,b);
}
void Solve(){
	get(n1,m1,a),get(n2,m2,b),get(n0,m0,c);
	deal(n1,m1,a,1),deal(n2,m2,b,-1),deal(n0,m0,c,0);
	upd();
	if(chk(q1-q2,p1-p2)) return cout<<"YES\n"<<q1-q2+X<<' '<<p1-p2+Y<<'\n',void();
	if(n0>0&&m0>0){
		swap(n0,n2),swap(m0,m2),swap(b,c);
		upd();
		if(chk(q1-q2,p1-p2)) return cout<<"YES\n"<<X+tx<<' '<<Y+ty<<'\n',void();//1,0,2
		swap(n0,n1),swap(m0,m1),swap(a,c);
		upd();
		if(chk(q1-q2,p1-p2)) return cout<<"YES\n"<<X-tx<<' '<<Y-ty<<'\n',void();//2,0,1
	} 
	cout<<"NO\n";
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	Solve();
	return 0;
}
```
