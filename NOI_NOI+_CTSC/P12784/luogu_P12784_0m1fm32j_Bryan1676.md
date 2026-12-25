## [ICPC 2024 Yokohama R] Beyond the Former Explorer


### Part 1 一个小问题

首先来思考如何判断终点是否在一个矩形内，很简单，我们只需要统计进入这个矩形的边数和离开这个矩形的边数，具体的，就是下面绿色部分走出去的边数和蓝色部分走进去的边数，特别的，如果初始点在矩形内，给入边加一，如果入边数大于出边数，说明 $\text{G}$ 在这个矩形里。

![](https://cdn.luogu.com.cn/upload/image_hosting/xx9zhfm8.png)

### Part 2 解法

然后就会有一个很 native 的做法，就是四分答案在哪个方向的矩形内，但你会发现这样的走路次数是 $16n=32000$ 的，非常容易爆。

但我们发现，如果我们确定了路径终点在左右哪个长方形内，我们就可以只去走那个方向的横向边，这样会给走路次数乘上一个 $\frac{3}{4}$ 的常数，就能过了。

### Part 3 实现

在实现时，我们可以封装一个函数（我这里是 ```go_to```）来走到某个坐标，用 ```map``` 存储每个走到过点上面的的箭头方向，再封装一个函数（我这里是 ```check```）。

剩下的一个分治即可解决，实现的无需过于精细，因为复杂度空余很大。

:::success[code]
```
#include<bits/stdc++.h>
using namespace std;

#define int long long
#define PII pair<int,int>
#define fi first
#define se second
#define mk make_pair
#define pb push_back
#define ivoid inline void
#define chk if(ch=='G') return

int nx=0,ny=0,n;
char ch;
map<PII,char> M;
// ^,<,v,>,.,G

void go_to(int x,int y){
	while(nx<x){
		nx++;
		cout<<"^"<<endl;
		cin>>ch;M[mk(nx,ny)]=ch;chk;
	}
	while(nx>x){
		nx--;
		cout<<"v"<<endl;
		cin>>ch;M[mk(nx,ny)]=ch;chk;
	}
	while(ny<y){
		ny++;
		cout<<">"<<endl;
		cin>>ch;M[mk(nx,ny)]=ch;chk;
	}
	while(ny>y){
		ny--;
		cout<<"<"<<endl;
		cin>>ch;M[mk(nx,ny)]=ch;chk;
	}
}

char get(int x,int y){
	if(M.find(mk(x,y))==M.end()) return '0';
	else return M[mk(x,y)];
}

int check(int x1,int y1,int x2,int y2){
	int cnt=(x1<=0&&y1<=0&&x2>=0&&y2>=0);
	for(int i=y1;i<=y2;i++){
		if(get(x1,i)=='v') cnt--;
		if(get(x1-1,i)=='^') cnt++;
		if(get(x2+1,i)=='v') cnt++;
		if(get(x2,i)=='^') cnt--;
	}
	for(int i=x1;i<=x2;i++){
		if(get(i,y1-1)=='>') cnt++;
		if(get(i,y1)=='<') cnt--;
		if(get(i,y2)=='>') cnt--;
		if(get(i,y2+1)=='<') cnt++;
	}
//	cout<<"chk:"<<x1<<" "<<y1<<" "<<x2<<" "<<y2<<" "<<cnt<<"\n";
	return cnt;
}

void solve(int x1,int y1,int x2,int y2){
	if(x2-x1<=1&&y2-y1<=1){
		go_to(x1,y1);chk;
		go_to(x1,y2);chk;
		go_to(x2,y1);chk;
		go_to(x2,y2);chk;
		return;
	}
//	cout<<"solve:"<<x1<<" "<<y1<<" "<<x2<<" "<<y2<<" "<<nx<<" "<<ny<<"\n";
	int mx=(x1+x2)/2,my=(y1+y2)/2;
//	cout<<mx<<" "<<my<<"\n";
	go_to(mx,my);chk;
	if(x2-x1>y2-y1){
		while(ny<y2){
			ny++;
			cout<<">"<<endl;
			cin>>ch;M[mk(nx,ny)]=ch;chk;
		}
		nx++;
		cout<<"^"<<endl;
		cin>>ch;M[mk(nx,ny)]=ch;chk;
		while(ny>y1){
			ny--;
			cout<<"<"<<endl;
			cin>>ch;M[mk(nx,ny)]=ch;chk;
		}
		nx--;
		cout<<"v"<<endl;
		cin>>ch;M[mk(nx,ny)]=ch;chk;
		while(ny<my){
			ny++;
			cout<<">"<<endl;
			cin>>ch;M[mk(nx,ny)]=ch;chk;
		}
		if(check(x1,y1,mx,y2)>0) solve(x1,y1,mx,y2);
		else solve(mx+1,y1,x2,y2);
	}
	else{
		while(nx<x2){
			nx++;
			cout<<"^"<<endl;
			cin>>ch;M[mk(nx,ny)]=ch;chk;
		}
		ny++;
		cout<<">"<<endl;
		cin>>ch;M[mk(nx,ny)]=ch;chk;
		while(nx>x1){
			nx--;
			cout<<"v"<<endl;
			cin>>ch;M[mk(nx,ny)]=ch;chk;
		}
		ny--;
		cout<<"<"<<endl;
		cin>>ch;M[mk(nx,ny)]=ch;chk;
		while(nx<mx){
			nx++;
			cout<<"^"<<endl;
			cin>>ch;M[mk(nx,ny)]=ch;chk;
		}
		if(check(x1,y1,x2,my)>0) solve(x1,y1,x2,my);
		else solve(x1,my+1,x2,y2);
	}
}

signed main(){
	cin>>n;
	M[mk(0,0)]='^';
	solve(-n,-n,n,n);
	return 0;
}
```
:::
