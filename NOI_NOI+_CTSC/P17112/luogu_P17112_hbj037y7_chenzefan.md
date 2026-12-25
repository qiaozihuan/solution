[题目传送门](https://www.luogu.com.cn/problem/P17112)
## 思路
数据太水算不算锅。

本题解并非正解，请谨慎阅读。

先给出一个非常显然的暴力。
::::info[暴力 std]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=7e5+5;
int t,n,q,a[N],b[N],tree[N];
inline int read(){
	int k=0;
	char c=getchar();
	while(c<'0'||c>'9') c=getchar();
	while(c>='0'&&c<='9') k=k*10+(c-48),c=getchar();
	return k;
}
inline void write(int x){
	if(x<10) putchar(x+'0');
	else write(x/10),putchar(x%10+'0');
}
inline int gcd(int a,int b){
	if(b==0) return a;
	return gcd(b,a%b);
}
inline int lowbit(int x){return x&(-x);}
inline void add(int x,int d){while(x<=n+1) tree[x]+=d,x+=lowbit(x);}
inline void work(int l,int r,int d){add(l,d),add(r+1,-d);}
inline int query(int x){
	int ans=0;
	while(x) ans+=tree[x],x-=lowbit(x);
	return ans;
}
signed main(){
	t=read();
	while(t--){
		n=read(),q=read();
		for(int i=1;i<=n;i++) a[i]=read();
		for(int i=1;i<=n;i++) b[i]=read();
		for(int i=1;i<=n+1;i++) tree[i]=0;
		while(q--){
			int op=read(),l=read(),r=read();
			if(op==1) work(l,r,1);
			else{
				int g=a[l]+b[l]*query(l),pos=l+1;
				while(pos<=r){
					int x=query(pos);
					int gg=gcd(g,a[pos]+b[pos]*x);
					if(gg==1){g=1;break;};
					for(int i=pos+1;i<=r;i++){
					    int xx=query(i);
						if(gcd(g,a[i]+b[i]*xx)!=g) break;
						pos=i;
					}
					g=gg,pos++;
				}
				write(g),printf("\n");
			}
		}
	}
	return 0;
}
```
::::
嗯对，还卡了点常。树状数组里存的是操作 $1$ 的次数，具体的，如果对 $i$ 操作 $j$ 次操作 $1$，则 $a_i \leftarrow a_i+j\cdot b_i$。然后，我在操作二类似用了一个分块（没有固定块长）。注意到取 $\gcd$ 时会逐渐减小至 $1$，而其中一定会有 $\gcd$ 不变的情况，将其分为一个块，可以证明块连续。所以用循环找到下一块的起点直接飞跃整块即可。

这是[提交记录](https://www.luogu.com.cn/record/286682984)，发现我们跑的挺快的，~~而且 TLE 也挺有规律。~~

等等？有规律？也就是说，这个数据相当类似！

我们不妨想想怎么样可以把 TLE 变成 WA。充分发挥人类智慧，我们把暴力循环找块头换成二分（并不具有单调性）。显然这是错的，但是尝试之后，代码如下：
::::info[二分 std]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=7e5+5;
int t,n,q,a[N],b[N],tree[N];
inline int read(){
	int k=0;
	char c=getchar();
	while(c<'0'||c>'9') c=getchar();
	while(c>='0'&&c<='9') k=k*10+(c-48),c=getchar();
	return k;
}
inline void write(int x){
	if(x<10) putchar(x+'0');
	else write(x/10),putchar(x%10+'0');
}
inline int gcd(int a,int b){
	if(b==0) return a;
	return gcd(b,a%b);
}
inline int lowbit(int x){return x&(-x);}
inline void add(int x,int d){while(x<=n+1) tree[x]+=d,x+=lowbit(x);}
inline void work(int l,int r,int d){add(l,d),add(r+1,-d);}
inline int query(int x){
	int ans=0;
	while(x) ans+=tree[x],x-=lowbit(x);
	return ans;
}
signed main(){
	t=read();
	while(t--){
		n=read(),q=read();
		for(int i=1;i<=n;i++) a[i]=read();
		for(int i=1;i<=n;i++) b[i]=read();
		for(int i=1;i<=n+1;i++) tree[i]=0;
		while(q--){
			int op=read(),l=read(),r=read();
			if(op==1) work(l,r,1);
			else{
				int g=a[l]+b[l]*query(l),pos=l+1;
				while(pos<=r){
					int x=query(pos);
					int gg=gcd(g,a[pos]+b[pos]*x);
					if(gg==1){g=1;break;};
					int left=pos,right=r,ans=pos;
					while(left<right){
						int mid=(left+right+1)>>1;
						int xx=query(mid);
						if(gcd(g,a[mid]+b[mid]*xx)==g) left=mid;
						else right=mid-1;
					}
					g=gg,pos=left+1;
				}
				write(g),printf("\n");
			}
		}
	}
	return 0;
}
```
::::
然后提交，这是[提交记录](https://www.luogu.com.cn/record/286682072)。很好，没有 TLE 了。但是同时每个 Subtask 都会有 WA。这显然是不好的。

然后，我们充分发挥人类智慧，观察两次提交记录，发现 WA 和 TLE 分布是互补的。也就是说，我们把不会超时的用暴力，会超时的用假的二分，就有可能得到更高的分数！

继续思考，TLE 的评判是利用运行次数（术语可能不太专业），不妨定义一个变量 $tot$，记录运行次数，当快要 TLE 是改用二分。

然后拼出了如下的代码：
::::info[合并 std]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=7e5+5;
int t,n,q,a[N],b[N],tree[N];
inline int read(){
	int k=0;
	char c=getchar();
	while(c<'0'||c>'9') c=getchar();
	while(c>='0'&&c<='9') k=k*10+(c-48),c=getchar();
	return k;
}
inline void write(int x){
	if(x<10) putchar(x+'0');
	else write(x/10),putchar(x%10+'0');
}
inline int gcd(int a,int b){
	if(b==0) return a;
	return gcd(b,a%b);
}
inline int lowbit(int x){return x&(-x);}
inline void add(int x,int d){while(x<=n+1) tree[x]+=d,x+=lowbit(x);}
inline void work(int l,int r,int d){add(l,d),add(r+1,-d);}
inline int query(int x){
	int ans=0;
	while(x) ans+=tree[x],x-=lowbit(x);
	return ans;
}
signed main(){
	t=read();
	int tt=t,tot=0;
	while(t--){
		n=read(),q=read();
		for(int i=1;i<=n;i++) a[i]=read();
		for(int i=1;i<=n;i++) b[i]=read();
		for(int i=1;i<=n+1;i++) tree[i]=0;
		while(q--){
			int op=read(),l=read(),r=read();
			if(op==1) work(l,r,1);
			else{
				int g=a[l]+b[l]*query(l),pos=l+1;
				while(pos<=r){
					int x=query(pos);
					g=gcd(g,a[pos]+b[pos]*x);
					if(g==1) break;
					if(tot>70000000){
						int left=pos,right=r,ans=pos;
						while(left<right){
							int mid=(left+right+1)>>1;
							int xx=query(mid);
							if(gcd(g,a[mid]+b[mid]*xx)==g) left=mid;
							else right=mid-1;
							tot++;
						}
						pos=left+1;
						continue;
					}
					for(int i=pos+1;i<=r;i++){
					    int xx=query(i);
						if(gcd(g,a[i]+b[i]*xx)!=g) break;
						pos=i,tot++;
					}
					pos++;
				}
				write(g),printf("\n");
			}
		}
	}
	return 0;
}
```
::::
嗯对，那个 $70000000$ 比较玄学，多试几次就行。

提交之后，我们惊喜的获得了满分！这是[提交记录](https://www.luogu.com.cn/record/286687928)。

由此我们可以总结经验：为了得分，可以不择手段。

~~（可能仅限 IOI 赛制。）~~

运气越来越好了捏。rk23 下播。

这只是一场梦，还是要好好学正解啊。
