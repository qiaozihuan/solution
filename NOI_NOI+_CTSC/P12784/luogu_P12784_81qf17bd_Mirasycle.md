首先有一个显然的二分做法，就是直接二分答案在哪一列。然后遍历列得到答案。可以通过两列之间左右箭头数量的大小关系得出终点在左还是在右。注意你不能对于一列的左右箭头进行二分，不然在数量相等的时候无法判断。必须对于两列之间的空隙二分，统计左边列的右箭头，右边列的左箭头，如果个数相等的话可以通过初始进入方向来判断。

可惜，这个做法常数过大，无法通过。

考虑对于行列同时二分，写成分治形式，行和列交替进行二分缩小。可以得到答案是处于一个矩形范围内，我们现在需要将这个矩形顺着红线一分为二。

![](https://cdn.luogu.com.cn/upload/image_hosting/u1rroalc.png)

一个很直接的思路就是扫描这条红线，计算跨过其两边的次数。但是我们发现这条红线并没有抵住黑色方框的上下边界，所以我们统计到的跨越左右的次数是不完整的。

有一个巧妙的处理方法，将绿色方框内红线左边看成一个点，红线右边看成一个点，绿色框框之外黑框之内看成一个点。这样子我们有三个点，可以通过统计跨过红线的次数，跨过绿线的次数来得到三个点之间的有向边关系。于是整个问题就变成了欧拉路径问题！通过比较点 $(n+1,n+1)$ 和三个矩形的关系，我们可以得到起点是在哪个点内部。根据所有都要经过恰好一次边的信息，可以唯一确定终点。肯定不能直接模拟，我们考虑使用度数来解决这个问题，一个点能成为终点，要么其入读大于出度，要么其入度等于出度且其为起点。找到终点之后，直接往其中一个矩形递归即可。

每次对着红线两端行走一下即可，绿色的线两端不需要行走，因为绿线必定是之前某次的分割线，也就是意味着格子上面的值之前肯定走过了，我们用一个数组保存，调用之前的信息就行了。

最终的次数是 $12n$ 左右。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn=4e3+10;
char a[maxn][maxn],C;
int in[5],out[5],x,y,n;
char move(char c){
	cout<<c<<endl;
	if(c=='^') x--; if(c=='v') x++;
	if(c=='<') y--; if(c=='>') y++;
	cin>>a[x][y]; return a[x][y];
}
bool to(int sx,int sy){
	while(x<sx){
		C=move('v');
		if(C=='G') return 1;
	}
	while(x>sx){
		C=move('^');
		if(C=='G') return 1;
	}
	while(y<sy){
		C=move('>');
		if(C=='G') return 1;
	}
	while(y>sy){
		C=move('<');
		if(C=='G') return 1;
	}
	return 0;
}
void init(){ for(auto i:{0,1,2}) in[i]=out[i]=0; }
bool IN(int x,int y,int x1,int x2,int y1,int y2){ return x1<=x&&x<=x2&&y1<=y&&y<=y2; }
void getrow(int u,int v,int l,int r,int y){
	for(int i=l;i<=r;i++){
		if(a[i][y]=='>') in[v]++,out[u]++;
		if(a[i][y+1]=='<') in[u]++,out[v]++;
	}
}
void getline(int u,int v,int l,int r,int x){
	for(int i=l;i<=r;i++){
		if(a[x][i]=='v') out[u]++,in[v]++;
		if(a[x+1][i]=='^') in[u]++,out[v]++;
	}
}
void solve(int lx,int rx,int ly,int ry,int t){
	if(!t){//div line
		int m1=(lx+rx)>>1,m2=(ly+ry)>>1; init();
		if(to(m1,m2)) return ; if(to(m1,ry)) return ;
		if(to(m1+1,ry)) return ; if(to(m1+1,ly)) return ;
		if(to(m1,ly)) return ; if(to(m1,m2)) return ;
		for(int i=ly;i<=ry;i++){
			if(a[m1][i]=='v') in[1]++,out[0]++;
			if(a[m1+1][i]=='^') in[0]++,out[1]++;
		}
		getrow(2,0,lx,m1,ly-1); getrow(0,2,lx,m1,ry); getrow(2,1,m1+1,rx,ly-1); 
		getrow(1,2,m1+1,rx,ry); getline(2,0,ly,ry,lx-1); getline(1,2,ly,ry,rx);
		int S=2,T=2;
		if(IN(n+1,n+1,lx,m1,ly,ry)) S=0;
		else if(IN(n+1,n+1,m1+1,rx,ly,ry)) S=1;
		for(auto i:{2,1,0}){
			if(in[i]==out[i]&&i==S) T=i;
			if(in[i]>out[i]) T=i;
		} assert(T<2);
		if(!T) solve(lx,m1,ly,ry,t^1);
		else solve(m1+1,rx,ly,ry,t^1);
	}else{//div row
		int m1=(lx+rx)>>1,m2=(ly+ry)>>1; init();
		if(to(m1,m2)) return ; if(to(lx,m2)) return ;
		if(to(lx,m2+1)) return ; if(to(rx,m2+1)) return ;
		if(to(rx,m2)) return ; if(to(m1,m2)) return ;
		for(int i=lx;i<=rx;i++){
			if(a[i][m2]=='>') in[1]++,out[0]++;
			if(a[i][m2+1]=='<') in[0]++,out[1]++;
		}
		getline(2,0,ly,m2,lx-1); getline(0,2,ly,m2,rx); getline(2,1,m2+1,ry,lx-1); 
		getline(1,2,m2+1,ry,rx); getrow(2,0,lx,rx,ly-1); getrow(1,2,lx,rx,ry);
		int S=2,T=2;
		if(IN(n+1,n+1,lx,rx,ly,m2)) S=0;
		else if(IN(n+1,n+1,lx,rx,m2+1,ry)) S=1;
		for(auto i:{2,1,0}){
			if(in[i]==out[i]&&i==S) T=i;
			if(in[i]>out[i]) T=i;
		} assert(T<2);
		if(!T) solve(lx,rx,ly,m2,t^1);
		else solve(lx,rx,m2+1,ry,t^1);
	}
}
int main(){
	cin>>n; x=n+1; y=n+1;
	for(int i=0;i<=2*n+2;i++)
		for(int j=0;j<=2*n+2;j++) a[i][j]='?';
	a[x][y]='^'; solve(1,2*n+1,1,2*n+1,1);
	return 0;
}
```
