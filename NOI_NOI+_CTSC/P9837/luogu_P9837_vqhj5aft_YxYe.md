# P9837 汪了个汪

这是一道可以找规律的喵喵构造题（[传送门](https://www.luogu.com.cn/problem/P9837)）

[博客食用效果更佳](https://www.luogu.com.cn/blog/YxYe/solution-p9837)

## Con

赛时看着样例找规律 + 类似数独的手玩过了。

## Pre

我会看图观察样例！

```
1
2 3
4 2 5
3 5 1 4
5 4 3 1 2
```

看最左列：1/2；4/3；5

好像有规律？（在后面做 $n$ 为偶数时找规律有用）

然而看左数第二/三列，貌似没特别明显的规律。

看最右列：1/3/5；4/2

看右数第二列：2/2；1/1

好像有规律？？（本文介绍的主要规律）

—————————以下图片可能令聪明的你提前知道规律，想自己思考的读者们请跳过分割线—————————

为了找规律，我以样例照葫芦画瓢，完成了本蒟蒻的赛时草稿图：

![](https://cdn.luogu.com.cn/upload/image_hosting/nxv2vj3w.png)

此图上面两个是 $n$ 为奇数时的 $n=7/9$，下面是 $n$ 为偶数时的 $n=6/4$。

—————————————我是分割线—————————————

这里给出一些有一些填数的必要条件：

1. 第一列所有数不同。
2. 每一行的所有数不同。
3. 相邻的二元组匹配不重，那么我们可以推出每个数最多存在 $n-1$ 个匹配，而整个金字塔就有 $n\times(n-1)$ 个匹配，所以我们需要让每个数都和其它数匹配成二元组。

建议思考时从找一个数的匹配入手，利用条件 3 和条件 1/2 相结合来填。

### Sol

 _关于上面那张图是如何画出来的_ 

#### $n$ 为奇数部分

以 $n=9$ （右上角那张图）的情况为例：可以发现存在规律从最右列往左下角的四个一循环。

如右四列：

1. (1/3/5/7/9)；(8/6/4/2) **先奇数等差再反向偶数等差**
2. (2/1)；(2/1)；(2/1)；(2/1) **偶奇交替**
3. (4/6/8)；(9/7/5/3) **先偶数等差再反向奇数等差**
4. (3/4)；(3/4)；(3/4) **奇偶交替**

**然而在我画出这张图之前我根据样例的思考：**

- 我们依照样例的操作，因为从右开始列举已经有一些规律的苗头，所以我们从右开始依照类似的操作画。然后第二列先依照样例 2/2/2...1/1/1...

- 然后第三列为了有规律，刚好是第一列操作反过来。对照数字 2 的二元组匹配发现不错。同理，第四列也是第二列的操作反过来。

关于为啥我改成了奇偶交替，这是因为我一开始像数独那样手玩时模拟的是奇偶交替的，后来发现二者并不会对答案造成影响，可以互换。

也就是说，你也可以这样画图：

```
1
2 3
4 2 5
3 6 2 7
5 3 7 1 6
6 7 4 5 1 4
7 5 6 4 3 1 2
```

和右上角那张我画的是等价的。

#### $n$ 为偶数部分

和奇数差不多，但是我们发现，假如先填最左和最右列，那么如果按照样例这样显然是不可行的，因为再填的数一定会和两边的数组成二元组产生两个贡献，最后这个数就一定有偶数个二元组，显然在 $n$ 为偶数时一个数的二元组匹配应该是奇数。

所以我们稍微修改一下最右列为**先奇数等差再反向奇数等差**。

这样我们类似的偶数部分规律就是：

- 1/3/5；5/3/1 **先奇数等差再反向奇数等差**
- 2/1；2/1；2/1；2/1 **偶奇交替**
- 4/6；6/4 **先偶数等差再反向偶数等差**
- 3/4；3/4；3/4 **奇偶交替**

## Code

具体实现就是分 $n$ 的奇/偶两类，然后依次填充从右往左每一列。

码分奇丑勿喷

```cpp
//#pragma GCC optimize(2)
//#pragma GCC optimize(3)
//#pragma GCC optimize("Ofast")
//#pragma GCC optimize("inline")
#include<bits/stdc++.h>
#define ll long long
#define ull unsigned long long
#define db double
#define fo(i,a,b) for(int i=(a);i<=(b);i++)
#define fp(i,a,b) for(int i=(a);i<(b);i++)
#define de(i,a,b) for(int i=(a);i>=(b);i--)
#define fs(i,u) for(int i=head[u];i;i=nxt[i])
#define pii pair<int, int>
#define pdd pair<db,db>
#define pb push_back
#define fir first
#define sec second
#define ls (now<<1)
#define rs (now<<1|1)
#define mid ((l+r)>>1)
#define lowbit(x) (x&(-x))
using namespace std;
inline ll rd(){
	ll x=0,f=1;char ch=getchar();
	while(!isdigit(ch)){
		if(ch=='-')f=-1;
		ch=getchar();
	}
	while(isdigit(ch)){
		x=(x<<1)+(x<<3)+(ch^48);
		ch=getchar();
	}
	return x*f;
}
const int maxn=4004;
const ll mod=11451419198102353;
int n,m,a[maxn][maxn];
void jioufanzhuan(int x,int y,int s){
	int now=s;
	while(now<=n){
		a[x][y]=now;
		x++;y++;now+=2;
	}
	now=n-(s&1);
	while(now>=s-(s%2==0)){
		a[x][y]=now;
		x++;y++;now-=2;
	}
}
void lianggezhuan(int x,int y,int p,int q){
	while(x<=n){
		a[x][y]=p;
		x++;y++;
		a[x][y]=q;
		x++;y++;
	}
}
void tongfanzhuan(int x,int y,int s){
	int now=s;
	while(now<=n){
		a[x][y]=now;
		x++;y++;now+=2;
	}
	now-=2;
	while(now>=s){
		a[x][y]=now;
		x++;y++;now-=2;
	}
}
void erdangezhuan(int x,int y,int p,int q){
	while(x<=n){
		a[x][y]=p;
		x++;y++;
		a[x][y]=q;
		x++;y++;
	}
	a[x][y]=p;
}
void print(){
	fo(i,1,n){
		fo(j,1,i){
			printf("%d ",a[i][j]);
		}puts("");
	}
}
int main(){
	freopen("woof.in","r",stdin);
	freopen("woof.out","w",stdout);
	n=rd();m=rd();
	if(n&1){
		for(int i=1;i<=n;i+=2){
			jioufanzhuan(i,1,i+(i%4==3));
			lianggezhuan(i+1,1,i+(i%4==1),i+(i%4==3));
		}
		a[n][1]=n;
		print();
	}else{
		for(int i=1;i<=n;i+=2){
			tongfanzhuan(i,1,i+(i%4==3));
			erdangezhuan(i+1,1,i+(i%4==1),i+(i%4==3));
		}
		print();
	}
	return 0;
}
```

完结撒花 * ★,°*:.☆(￣▽￣)/$:* .°★ * 觉得不错就点个赞吧❤
