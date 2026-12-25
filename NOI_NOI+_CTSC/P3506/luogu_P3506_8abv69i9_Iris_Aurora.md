发现如果 $s$ 数组全部符号为 $<$ 那么就是最长上升子序列了，这个是经典问题可以用树状数组维护，那么我们考虑推广到本题。

我们令 $f_i$ 表示以 $i$ 位置结尾的满足条件的序列的最大长度。我们考虑它从 $j(i<j)$ 转移过来，发现如果 $f_j$ 确定，那么 $i,j$ 之间的符号也确定。

所以我们考虑在计算出每个位置的 $f_i$ 之后根据 $f_i$ 确定的符号分别维护，对于符号 $<,>$，我们分别维护一个树状数组，对于符号 $=$ 我们维护一个数组，每次取三种情况中较大的那种即可（很明显不会出现两种情况答案相等的情况，可以证明在 $i$ 处取最大的 $f_j$ 转移一定最优）。

附上代码：

```c++
#include<bits/stdc++.h>
#define FL(i,a,b) for(int i=(a);i<=(b);i++)
#define FR(i,a,b) for(int i=(a);i>=(b);i--)
#define ll long long
#define PII pair<int,int>
using namespace std;
const int MAXN = 5e5 + 10;
const int MR = 1e6 + 10;

int n,K,ans=0,id=-1;
int a[MAXN];
char s[MAXN];
PII eq[MR]; 
int f[MAXN],las[MAXN]; 
int st[MAXN],top=0;

struct BIT1{
	#define lowbit(x) (x&(-x))
	PII c[MR];
	void update(int x,PII k){
		while(x<MR){
			c[x]=max(c[x],k);
			x+=lowbit(x); 
		}
	}
	PII query(int x){
		PII res={0,0};
		while(x){
			res=max(res,c[x]);
			x-=lowbit(x);
		}
		return res;
	}
}T1;

struct BIT2{
	#define lowbit(x) (x&(-x))
	PII c[MR];
	void update(int x,PII k){
		while(x){
			c[x]=max(c[x],k);
			x-=lowbit(x); 
		}
	}
	PII query(int x){
		PII res={0,0};
		while(x<MR){
			res=max(res,c[x]);
			x+=lowbit(x);
		}
		return res;
	}
}T2;

int main(){
	scanf("%d%d",&n,&K);
	FL(i,1,n) scanf("%d",&a[i]);
	FL(i,1,K) scanf(" %c",&s[i]);
	FL(i,1,n){
		PII mx={0,0};
		mx=max(mx,T1.query(a[i]-1));
		mx=max(mx,T2.query(a[i]+1));
		mx=max(mx,eq[a[i]]);
		f[i]=++mx.first;
		las[i]=mx.second;
		mx.second=i;
//		printf("(%d %d %d)\n",i,f[i],las[i]);
		char op=s[(f[i]-1)%K+1];
		if(op=='=') eq[a[i]]=max(eq[a[i]],mx);
		else if(op=='<') T1.update(a[i],mx);
		else T2.update(a[i],mx);
		if(f[i]>ans) ans=f[i],id=i;
	}
	printf("%d\n",ans);
	while(id){
		st[++top]=id;
		id=las[id];
	}
	while(top) printf("%d ",a[st[top]]),top--;
	puts("");
}
```
