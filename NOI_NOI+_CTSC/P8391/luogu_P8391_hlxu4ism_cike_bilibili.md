# 思路
正难则反，从前跳到后显然是不好实现的，所以可以考虑从后跳到前。问题转化为在一个区间内挑选一个右端点对应的区间跳过去。

显然，选到的区间对应的左端点越靠左，能够在新区间选择的区间就越多，所以在区间内贪心选择左端点最靠左的区间即可，可以用 ST 表维护。

容易看出，每一个区间所对应的下一个区间都是固定的，所以可以使用倍增加速。

# AC code

```cpp
#include <bits/stdc++.h>
using namespace std;
inline int read(){
	int ans=0,w=1;
	char ch=getchar();
	while(ch<'0'||ch>'9'){
		if(ch=='-')w=-1;
		ch=getchar();
	}
	while(ch>='0'&&ch<='9'){
		ans=(ans<<1)+(ans<<3)+ch-'0';
		ch=getchar();
	}
	return w*ans;
}
int n,m;
struct node{
	int l;
	int r;
	int id;
}a[100005],b[100005];
bool cmp(node a,node b){
	if(a.r==b.r)return a.l<b.l;
	return a.r<b.r;
}
int st[100005][25];
int belong[100005];
int ge[100005][25];
void init(){
	for(int j=1;(1<<j)<=n;j++){
		for(int i=1;i+(1<<j)-1<=n;i++){
			(st[i][j-1]>st[i+(1<<(j-1))][j-1])?ge[i][j]=ge[i+(1<<(j-1))][j-1]:ge[i][j]=ge[i][j-1];
			st[i][j]=min(st[i][j-1],st[i+(1<<(j-1))][j-1]);
		}
	}
}
int query(int l,int r){
	int p=log2(r-l+1);
	return (st[l][p]>st[r-(1<<p)+1][p])?ge[r-(1<<p)+1][p]:ge[l][p] ;
}
int ne[100005][25];
int main(){
	n=read();
	m=read();
	for(int i=1;i<=n;i++){
		int x=read(),y=read();
		a[i]={x,y,i};
		b[i]={x,y,i};
	}
	stable_sort(a+1,a+1+n,cmp);
	for(int i=1;i<=n;i++){
		st[i][0]=a[i].l;
		ge[i][0]=a[i].id;
	}
	init();
	for(int i=1;i<=n;i++){
		int L=1,R=i;
		while(L<R){
			int mid=(L+R)>>1;
			if(a[mid].r<a[i].l)L=mid+1;
			else R=mid;
		}
		if(L!=i) ne[a[i].id][0]=query(L,i);
		else ne[a[i].id][0]=0;
	}
	for(int j=1;(1<<j)<=n;j++){
		for(int i=1;i<=n;i++){
			ne[i][j]=ne[ne[i][j-1]][j-1];
		}
	}
	while(m--){
		int ans=0;
		int x=read(),y=read();
		if(b[x].r>b[y].r){
			printf("impossible\n");
			continue;
		}
		if(x==y){
			printf("0\n");
			continue;
		}
		if(b[y].r>=b[x].r&&b[y].l<=b[x].r){
			printf("1\n");
			continue;
		}
		for(int i=24;i>=0;i--){
			if(ne[y][i]&&b[ne[y][i]].l>b[x].r)y=ne[y][i],ans+=(1<<i);
		}
		if(ne[y][0]==0){
			printf("impossible\n");
		}
		else{
			printf("%d\n",ans+2);
		}
	}
}
```
