[Two Walls](https://www.luogu.com.cn/problem/P9875)

阴间计算几何。

观察到答案至多为 $2$，先判断 $A$ 和 $B$ 之间有几堵墙。

若没有墙则答案为 $0$，若只有一堵墙或有两堵墙但其中任意一堵墙为端点阻拦，则答案为 $1$。

图为一种端点阻拦的情况

![端点阻拦](https://cdn.luogu.com.cn/upload/image_hosting/x56ksddm.png)

否则一定是一个类似于交叉的结构且 $A$ 和 $B$ 分别在两侧，将四个点按照在线段 $AB$ 的左 $/$ 右边分成两类，每边各两个，然后用叉乘判断 $A$ 和 $B$ 两个点分别与同侧的点引出的射线能否相交即可，若能相交则答案为 $1$，否则答案为 $2$。

![答案为1](https://cdn.luogu.com.cn/upload/image_hosting/3bl34rhf.png)

![答案为2](https://cdn.luogu.com.cn/upload/image_hosting/oq18vqa9.png)

注意精度问题，在判断两个线段有无交点时要使用叉乘。

Code:
```cpp
#include<bits/stdc++.h>
typedef long long ll;
typedef long double ld;
using namespace std;
const ll N=110,M=1010,INF=1e9+7;
ll T,n,tot;
struct node{
	ll x,y;
	void read(){
		ll xx,yy;
		scanf("%lld%lld",&xx,&yy);
		x=xx;y=yy;
	}
	node(ll xx=0,ll yy=0){x=xx,y=yy;}
}p[N],A,B,C,D,E,F;

ll max(ll x,ll y){return x>y?x:y;}
ll min(ll x,ll y){return x<y?x:y;}
node operator +(node a, node b){return {a.x+b.x,a.y+b.y};}
node operator -(node a, node b){return {a.x-b.x,a.y-b.y};}

ll operator *(node a,node b){return a.x*b.x+a.y*b.y;}
ll operator ^(node a,node b){return a.x*b.y-a.y*b.x;}

bool check(node a,node b,node c,node d){
    if(max(a.x,b.x)<min(c.x,d.x)||max(a.y,b.y)<min(c.y,d.y)||
        max(c.x,d.x)<min(a.x,b.x)||max(c.y,d.y)<min(a.y,b.y))return 0;
    return 1;
}
bool judge(node p,node a,node b){return ((b-a)^(p-a))>0;}

int inter(node a,node b,node c,node d){
    if (!check(a,b,c,d))return 0;
    node cd=d-c,ca=a-c,cb=b-c;
    ll x=cd^ca,y=cd^cb;
    if(x>0&&y>0)return 0;
    if(x<0&&y<0)return 0;
    node ab=b-a,ac=c-a,ad=d-a;
    x=ab^ac,y=ab^ad;
    if(x>0&&y>0)return 0;
    if(x<0&&y<0)return 0;
    if(x==0||y==0)return 1;
    return 2;
}
void solve(){
	tot=0;
	A.read();B.read();
	C.read();D.read();
	E.read();F.read();
	
	tot=inter(A,B,C,D)+inter(A,B,E,F);
	if(tot==0){
		puts("0");
		return;
	}
	else if(tot!=4){
		puts("1");
		return;
	}
	else{
		node l1=C,r1=D,l2=E,r2=F;
		if(judge(r1,A,B))swap(l1,r1);
		if(judge(r2,A,B))swap(l2,r2);
		if((((l1-A)^(l2-B))>0&&((l2-A)^(l1-B))>0)||
			(((r1-B)^(r2-A))>0&&((r2-B)^(r1-A))>0)){
			puts("1");
			return;
		}
	}
	puts("2");
}
int main(){
	scanf("%lld",&T);
	while(T--)solve();
	return 0;
}
```
