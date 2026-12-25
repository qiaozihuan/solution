## 思路

![](https://cdn.luogu.com.cn/upload/image_hosting/c35dmmdl.png)

我们考虑对于这种情况，什么时候往 $(a,l) \rightarrow (b,l) \rightarrow (b,r)$ 走。先往下走比先往右走更优当且仅当 $\frac{A_b-A_a}{b-a}<\frac{B_r-B_l}{r-l}$，反之则先往右更优。若一个合法的 $\frac{A_x-A_y}{x-y}$ 足够大，使得 $\frac{A_x-A_y}{x-y}>\frac{B_r-B_l}{r-l}$ 一定成立，那么我们可以删除 $y$ 对应的一整行。

![](https://cdn.luogu.com.cn/upload/image_hosting/i87unqp9.png)

对于这个网格图我们可以发现对于 $x=4,y=5$ 可以使得 $\frac{A_x-A_y}{x-y}$ 足够大，因此我们不会在第 $5$ 行右转，也就可以认为第 $5$ 行被删除了。

![](https://cdn.luogu.com.cn/upload/image_hosting/vaxqhl94.png)

可以通过链表和优先队列实现，总复杂度 $O(n\log n)$。

## AC 代码
```cpp
#include<bits/stdc++.h>
#define int long long
#define N 1000000
using namespace std;
struct Node{
	int v,next,prev,len;
	Node(){v=next=prev=len=0;}
};
struct Pair{
	double v;
	int id,kth;
	bool friend operator<(Pair x,Pair y){return x.v<y.v;} 
};
int n,m,la,lb,tag[N*2+5]={},ans=0,tot=0;
Node a[N*2+5];
priority_queue<Pair>q;
int read(){
	int f=1,g=0;
	char ch=getchar();
	while(ch<'0'||ch>'9'){
		if(ch=='-')f=-1;
		ch=getchar();
	}
	while('0'<=ch&&ch<='9'){
		g=g*10+ch-'0';
		ch=getchar();
	}
	return f*g;
}
void print(int x){
	if(x<0){
		putchar('-');
		x*=-1;
	}
	if(x>9)print(x/10);
	putchar(x%10+'0');
	return;
}
main(){
	n=read(),m=read();
	lb=n+m,la=n;
	for(int i=1;i<=n;i++)a[i].v=read(),a[i].prev=i-1;
	for(int i=1;i<=m;i++)a[i+n].v=read(),a[i+n].prev=(i==1?0:n+i-1);
	for(int i=1;i<n;i++)a[i].next=i+1,a[i].len=1,q.push({(a[i+1].v-a[i].v)*1.0,i+1,tag[i+1]=++tot});
	for(int i=1;i<m;i++)a[i+n].next=n+i+1,a[i+n].len=1,q.push({(a[n+i+1].v-a[i+n].v)*1.0,n+i+1,tag[n+i+1]=++tot});
	while(q.size()){
		while(q.size()&&tag[q.top().id]!=q.top().kth)q.pop();
		if(q.empty())break;
		if(q.top().id==la)ans+=a[a[la].prev].len*a[lb].v,la=a[la].prev;
		else if(q.top().id==lb)ans+=a[a[lb].prev].len*a[la].v,lb=a[lb].prev;
		else{
			a[a[q.top().id].prev].len+=a[q.top().id].len;
			a[a[q.top().id].prev].next=a[q.top().id].next;
			a[a[q.top().id].next].prev=a[q.top().id].prev;
			q.push({(a[a[q.top().id].next].v-a[a[q.top().id].prev].v)*1.0/a[a[q.top().id].prev].len,a[q.top().id].next,tag[a[q.top().id].next]=++tot});
		}
		q.pop();
	}
	print(ans);
	return 0;
}
```
