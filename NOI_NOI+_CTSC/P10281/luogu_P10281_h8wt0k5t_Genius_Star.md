### 思路：

对于 $(l_i,r_i,k_i)$，有 $(l_j,r_j)$ 满足条件当且仅当：

$$k_i \le \min(r_i,r_j)-\max(l_i,l_j)$$

相当于满足：

$$\begin{cases} k_i\le r_i-l_j \\ k_i \le r_j-l_i \\ k_i \le r_j-l_j\end{cases}$$

可以转化为：

$$\begin{cases} l_j \le r_i-k_i \\ r_j \ge l_i + k_i \\ r_j-l_j \ge  k_i \end{cases}$$

那么初始可以先按照 $k_i$ 从大到小排序，然后再复制一份按照 $r_j-l_j$ 从大到小排序，此时在复制的数组上走指针即可，每次将满足 $r_j-l_j \ge k_i$ 的加入集合。

此时我们要在集合中找满足 $r_j \ge l_i+k$ 且 $l_j \le r_i-k$ 的数量，是一个二维数点问题，可以使用树状数组套动态开点解决。

即维护前缀 $[1,x]$ 范围内 $l_j$ 的线段树，发现可以差分一下，就相当于 $[1,n] - [1,r_j-1]$ 的答案。

时空复杂度均为 $O(N \log^2 N)$。

这样我们会得到一大串的 MLE，于是考虑使用 cdq 分治算法。

但是现在我们发现条件好像无法直接维护，考虑新建 $n$ 个虚点，其 $k$ 的值为 $r_j-l_j$，此时按照 $k$ 的值从小到大进行排序即可。

此时我们要求的是右区间对左区间的贡献，考虑左区间按照 $l_i+k$ 从大到小排序，右区间按照 $r_j$ 从大到小排序，每次走指针时将满足条件的虚点的 $l_j$ 加入树状数组，最后对于每一个实点，求出 $[1,r_i-k]$ 内的点的数量即可。

时间复杂度为 $O(N \log^2 N)$，空间复杂度为 $O(N)$。

**注意离散化；且当 $k$ 相同时，应当编号较小的放到前面。**

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define lowbit(x) x&(-x)
using namespace std;
typedef double db;
const int N=400400;
inline int read(){
    register int x=0,f=1;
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
inline void write(register int x){
	if(x<0){
		putchar('-');
		x=-x;
	}
	if(x>9)
	  write(x/10);
	putchar(x%10+'0');
}
int n,cnt;
int s[N],ans[N];
struct Node{
	int l,r;
	int k;
	int len;
	int id;
	int x,y;
}a[N];
class Tree{
public:
	int a[N];
	void add(int x){
		for(int i=x;i<=cnt;i+=lowbit(i))
		  a[i]++;
	}
	int qurey(int x){
		int ans=0;
		for(int i=x;i;i-=lowbit(i))
		  ans+=a[i];
		return ans;
	}
	void del(int x){
		for(int i=x;i<=cnt;i+=lowbit(i))
		  a[i]=0;
	}
}T;
bool cmp1(Node a,Node b){
	if(a.k==b.k)
	  return a.id<b.id;
	return a.k<b.k;
}
bool cmp2(Node a,Node b){
	if(a.x==b.x)
	  return a.id<b.id;
	return a.x>b.x;
}
bool cmp3(Node a,Node b){
	if(a.r==b.r)
	  return a.id<b.id;
	return a.r>b.r;
}
void cdq(int l,int r){
	if(l==r)
	  return ;
	int mid=(l+r)>>1;
	cdq(l,mid),cdq(mid+1,r);
	sort(a+l,a+mid+1,cmp2);
	sort(a+mid+1,a+r+1,cmp3);
	int i=l,j=mid+1;
	for(;i<=mid;i++){
		while(a[j].r>=a[i].x&&j<=r){
			if(a[j].id>n)
			  T.add(a[j].l);
			j++;
		}
		if(a[i].id<=n)
		  ans[a[i].id]+=T.qurey(a[i].y);
	}
	for(int i=mid+1;i<j;i++)
	  if(a[i].id>n)
	    T.del(a[i].l);
}
int main(){
	n=read();
	for(int i=1;i<=n;i++){
		a[i]={read(),read(),read(),0,i};
		a[i].len=a[i].r-a[i].l;
		a[i].x=a[i].l+a[i].k;
		a[i].y=a[i].r-a[i].k;
		s[++cnt]=a[i].l;
		s[++cnt]=a[i].y;
	}
	sort(s+1,s+cnt+1);
	cnt=unique(s+1,s+cnt+1)-(s+1);
	for(int i=1;i<=n;i++){
		a[i].l=lower_bound(s+1,s+cnt+1,a[i].l)-s;
		a[i].y=lower_bound(s+1,s+cnt+1,a[i].y)-s;
		a[n+i]=a[i];
		a[n+i].k=a[i].len;
		a[n+i].id+=n;
	}
	sort(a+1,a+n+n+1,cmp1);
//	for(int i=1;i<=2*n;i++){
//		cerr<<a[i].l<<' '<<a[i].r<<' '<<a[i].k<<' '<<a[i].id<<'\n';
//	}
	cdq(1,2*n);
	for(int i=1;i<=n;i++){
		write(ans[i]-1);
		putchar('\n');
	}
	return 0;
}
```
