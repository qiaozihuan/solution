目前唯一使用二进制的解，另外两篇解法拆高进制神秘缝合，感觉太反人类了。

注意到：

```txt
..###
...##
#...#
##...
###..
```

利用这种形状可以构造 $2^x$。然后试图拼拼图，发现不行。

考虑一条主线路，多次提取 $2^x$。

```txt
..##########
....########
.#....######
.#.#....####
.#.#.#....##
.#.#.#.#....
.#.#.#.#.#..
.#.#.#.#.#.#
.#.#.#.#.#.#
```

优化一下路径：

```txt
..##########
....########
.#....######
..?#....####
#?..?#....##
###?..?#....
#####?..?#..
#######?..?#
#########?..
```

斜对的问号选一个作为墙，表示该 $2^x$ 选不选。

然后你发现长炸了。

考虑用上面做法处理 $x\le30$ 累加，长大概为 $60$。

然后再开一条线路，先用最上面的做法乘 $2^{30}$，然后处理 $x\gt30$，长大概 $90$。

调一下界可以优秀很多，我懒。

举例：$k=1145141919810$ 的解，[link](https://www.luogu.com.cn/paste/e17p3yeu)。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const ll N=105;
ll n=100,w[N],k,l1,l2;
ll a[N][N],X[N],Y[N],nx=5,ny=1;
inline void ins(int x,int y){a[x][y]=1;}
inline void del(int x,int y){a[x][y]=0;}
inline void q1(int x,int y){while(y<n)a[x][++y]=1;while(x<n)a[++x][y]=1;}
inline void q2(int x,int y){while(x<n)a[++x][y]=1;while(y<n)a[x][++y]=1;}
int main(){
	ins(1,1),ins(1,2);
	ins(2,1);
	ins(3,1);
	ins(4,1);
	for(int i=0,x=1,y=3;i<30;i++,x+=1,y+=2){
		ins(x+0,y+0),ins(x+0,y+1);
		ins(x+1,y+0),ins(x+1,y+1),ins(x+1,y+2);
		ins(x+2,y+0)             ,ins(x+2,y+2);
		ins(x+3,y+0),ins(x+3,y+1),ins(x+3,y+2);
		l2++; X[l2]=x+2,Y[l2]=y;
		if(i==29) del(x+1,y+1),q1(x+3,y+2);
	}
	
	for(int i=0;i<30;i++,nx++,ny++){
		ins(nx+0,ny+0),ins(nx+0,ny+1);
		ins(nx+1,ny+0);
	}
	for(int i=0,x=nx,y=ny;i<30;i++,x+=1,y+=2){
		ins(x+0,y+0),ins(x+0,y+1);
		ins(x+1,y+0),ins(x+1,y+1),ins(x+1,y+2);
		ins(x+2,y+0)             ,ins(x+2,y+2);
		ins(x+3,y+0),ins(x+3,y+1),ins(x+3,y+2);
		l2++; X[l2]=x+2,Y[l2]=y;
		if(i==29) del(x+1,y+1),q2(x+3,y+2);
	}
	scanf("%lld",&k);
	while(k) w[++l1]=(k&1),k>>=1;
	for(int i=1;i<=l2;i++) if(!w[i]){
		del(X[i],Y[i]);
		if(i>=2) ins(X[i]+1,Y[i]-1);
	}
	printf("%d\n",n);
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++)
			if(a[i][j]) printf(".");
			else printf("#");
		puts("");
	}
	return 0;
}
```
