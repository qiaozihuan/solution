将限制写成一般形式：

$$S_i\ge X,~~T_i\ge Y,~~S_i+T_i\ge Z$$

我们可以将 $S_i+T_i$ 看作一个学生的第三个属性，那么原问题就转化成了模板的三维偏序问题。

注意比较函数 cmp 的内容。如果是从小到大排序，那么询问应该放在修改之前，并且分治时由右区间贡献给左区间。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=1e6+5;
struct node{
	int a,b,c,op,id;
}a[N];
int b[N],cc,n,m,ans[N];
struct BIT{
	int t[N];
	void insert(int x,int y){
		for(int i=x;i<=cc;i+=(i&(-i)))
		t[i]+=y;
	}
	int sum(int x){
		int ss=0;
		for(int i=x;i;i-=(i&(-i)))
		ss+=t[i];return ss;
	}
}T;
bool cmpa(node x,node y){
	if(x.a!=y.a)return x.a<y.a;
	if(x.b!=y.b)return x.b<y.b;
	if(x.c!=y.c)return x.c<y.c;
	return x.op>y.op;
}
bool cmpb(node x,node y){
	if(x.b!=y.b)return x.b<y.b;
	if(x.c!=y.c)return x.c<y.c;
	return x.op>y.op;
}
void solve(int l,int r){
	if(l==r)return;
	int mid=(l+r>>1);
	solve(l,mid);solve(mid+1,r);
	sort(a+l,a+mid+1,cmpb);
	sort(a+mid+1,a+r+1,cmpb);
	int pr=r;
	for(int i=mid;i>=l;i--){
		if(a[i].op==0)continue;
		while(pr>mid&&a[pr].b>=a[i].b){
			if(a[pr].op==0)T.insert(a[pr].c,1);
			pr--;
		}
		ans[a[i].id]+=T.sum(cc)-T.sum(a[i].c-1);
	}
	for(int i=pr+1;i<=r;i++)
	if(a[i].op==0)T.insert(a[i].c,-1);
}
int main(){
	scanf("%d%d",&n,&m);
	for(int i=1;i<=n;i++){
		scanf("%d%d",&a[i].a,&a[i].b);
		a[i].c=a[i].a+a[i].b;b[++cc]=a[i].c;
	}
	for(int i=1;i<=m;i++){
		scanf("%d%d%d",&a[i+n].a,&a[i+n].b,&a[i+n].c);
		a[i+n].op=1;a[i+n].id=i;b[++cc]=a[i+n].c;
	}
	sort(b+1,b+cc+1);cc=unique(b+1,b+cc+1)-b-1;
	for(int i=1;i<=n+m;i++)
	a[i].c=lower_bound(b+1,b+cc+1,a[i].c)-b;
	sort(a+1,a+n+m+1,cmpa);solve(1,n+m);
	for(int i=1;i<=m;i++)printf("%d\n",ans[i]);
	return 0;
}
```
