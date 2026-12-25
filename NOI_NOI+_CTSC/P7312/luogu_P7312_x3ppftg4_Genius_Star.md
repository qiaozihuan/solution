### 思路：

该题是判断一个矩形是否被其他矩形覆盖；注意，这里有一个小细节，如果两矩形的边是重合的，那么两者是不算覆盖的；所以初始要将右上角的横纵坐标都减去 $1$。

归纳一下当矩形 $i$ 被矩形 $j$ 覆盖的条件：

- 首先是矩形 $i$ 要出现在矩形 $j$ 前面：

$$time_i<time_j$$

- 其次是横轴有覆盖的：

$$\begin{cases} X_{i,l} \le X_{j,r} \\ X_{i,r} \ge X_{j,l} \end{cases}$$

- 然后是纵轴有覆盖的：

$$\begin{cases} Y_{i,l} \le Y_{j,r} \\ Y_{i,r} \ge Y_{j,l} \end{cases}$$

当上述五个条件都满足时，则矩形 $i$ 被矩形 $j$ 覆盖。

是一个偏序问题，尝试使用 cdq 分治，先按 $time$ 从小到大排序；然后分治的区间为 $[l,mid]$ 和 $[mid+1,r]$，将两个区间分别按照 $X_r$ 和 $X_l$ 排序。

则现在要考虑右区间是否覆盖了左区间，先按照 $X_{i,r} \ge X_{j,l}$ 进行走指针，然后考虑剩下的三个条件：

$$\begin{cases} X_{i,l} \le X_{j,r} \\ Y_{i,l} \le Y_{j,r} \\ Y_{i,r} \ge Y_{j,l} \end{cases}$$

发现可以用线段树进行维护，每次将区间 $[Y_{j,l},Y_{j,r}]$ 内每个数的值替换为与 $X_{j,r}$ 的较大值。

则最后询问时，如果矩形 $i$ 的纵轴被其他矩形覆盖了，则 $[Y_{i,l},Y_{j,r}]$ 内肯定有值。

但是还要满足 $X_{i,l} \le X_{j,r}$，则要取区间最大值 $Max$ 是否满足 $X_{i,l} \le Max$，因为如果最大值都小于了 $X_{i,l}$，那么其他值就肯定也小于 $X_{i,l}$。

注意每次分治结束后清空线段树，也可以打一个清空的懒标记；而且值域很大，需要离散化。

时间复杂度为 $O(N \log^2 N)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef double db;
const int N=100100;
inline int read(){
    int x=0,f=1;
    char c=getchar();
    while(c<'0'||c>'9'){
        if(c=='-')
          f=-1;
        c=getchar();
    }
    while(c>='0'&&c<='9'){
        x=(x<<1)+(x<<3)+(c^48);
        c=getchar();
    }
    return x*f;
}
inline void write(int x){
	if(x<0){
		putchar('-');
		x=-x;
	}
	if(x>9)
	  write(x/10);
	putchar(x%10+'0');
}
int n,cnt=0; 
int h[N<<2];
bool ans[N];
struct Node{
	int x1,x2,y1,y2;
	int id;
}A[N];
class Tree{
public:
	struct Node{
		int l,r;
		int Max;
		int tag;
		int lazy; 
	}X[N<<4];
	inline void pushup(int k){
		X[k].Max=max(X[k<<1].Max,X[k<<1|1].Max);
	}
	inline void push_down(int k){
		if(X[k].lazy==-1){
			X[k<<1].tag=X[k<<1|1].tag=X[k<<1].Max=X[k<<1|1].Max=0;
			X[k<<1].lazy=X[k<<1|1].lazy=-1;
			X[k].lazy=0;
		}
		if(X[k].tag){
			X[k<<1].tag=max(X[k<<1].tag,X[k].tag);
			X[k<<1|1].tag=max(X[k<<1|1].tag,X[k].tag);
			X[k<<1].Max=max(X[k<<1].Max,X[k].tag);
			X[k<<1|1].Max=max(X[k<<1|1].Max,X[k].tag);
			X[k].tag=0;
		}
	}
	inline void build(int k,int l,int r){
		X[k].l=l,X[k].r=r;
		X[k].Max=X[k].tag=0;
		if(l==r)
		  return ;
		int mid=(l+r)>>1;
		build(k<<1,l,mid);
		build(k<<1|1,mid+1,r);
	}
	inline void updata(int k,int l,int r,int v){
		if(X[k].l==l&&r==X[k].r){
			X[k].Max=max(X[k].Max,v);
			X[k].tag=max(X[k].tag,v);
			return ; 
		}
		push_down(k);
		int mid=(X[k].l+X[k].r)>>1;
		if(r<=mid)
		  updata(k<<1,l,r,v);
		else if(l>mid)
		  updata(k<<1|1,l,r,v);
		else{
			updata(k<<1,l,mid,v);
			updata(k<<1|1,mid+1,r,v);
		}
		pushup(k);
	}
	inline int qurey(int k,int l,int r){
		if(X[k].l==l&&r==X[k].r)
		  return X[k].Max;
		push_down(k);
		int mid=(X[k].l+X[k].r)>>1;
		if(r<=mid)
		  return qurey(k<<1,l,r);
		else if(l>mid)
		  return qurey(k<<1|1,l,r);
		else
		  return max(qurey(k<<1,l,mid),qurey(k<<1|1,mid+1,r));
	}
	inline void add(int k){
		X[k].lazy=-1;
		X[k].tag=X[k].Max=0;
	}
}T;
inline bool cmp1(const Node&x,const Node&y){
	return x.x2<y.x2;
}
inline bool cmp2(const Node&x,const Node&y){
	return x.x1<y.x1;
}
inline void cdq(int l,int r){
	if(l==r)
	  return ;
	int mid=(l+r)>>1;
	cdq(l,mid);
	cdq(mid+1,r);
	sort(A+l,A+mid+1,cmp2);
	sort(A+mid+1,A+r+1,cmp1);
	int i=l,j=mid+1;
	for(;i<=mid;i++){
		while(j<=r&&A[j].x1<=A[i].x2){
			T.updata(1,A[j].y1,A[j].y2,A[j].x2);
			j++;
		}
		ans[A[i].id]|=(T.qurey(1,A[i].y1,A[i].y2)>=A[i].x1);
	}
	T.add(1);
}
int main(){
	n=read();
	for(int a,b,c,d,i=1;i<=n;i++){
		a=read(),b=read(),c=read(),d=read();
		c+=a-1,d+=b-1;
		A[i]={a,c,b,d,i};
		h[++cnt]=a,h[++cnt]=b;
		h[++cnt]=c,h[++cnt]=d;
	}
	sort(h+1,h+cnt+1);
	cnt=unique(h+1,h+cnt+1)-(h+1);
	for(int i=1;i<=n;i++){
		A[i].x1=lower_bound(h+1,h+cnt+1,A[i].x1)-h;
		A[i].y1=lower_bound(h+1,h+cnt+1,A[i].y1)-h;
		A[i].x2=lower_bound(h+1,h+cnt+1,A[i].x2)-h;
		A[i].y2=lower_bound(h+1,h+cnt+1,A[i].y2)-h;
//		cout<<A[i].x1<<' '<<A[i].y1<<' '<<A[i].x2<<' '<<A[i].y2<<'\n';
	}
	T.build(1,1,cnt);
	cdq(1,n);
	for(int i=1;i<=n;i++){
		if(ans[i])
		  puts("NE");
		else
		  puts("DA");
	}
	return 0;
}
```
