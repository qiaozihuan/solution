# 题解
先发现一条重要性质：因为道路不能相交，所以把东侧的点按照纵坐标排序后，若纵坐标为 $y_1$ 和 $y_2$ 的两个东侧点能够到达西侧的点 $a$，那么纵坐标在 $[y_1,y_2]$ 之间的所有东侧点如果能到达西侧，一定到达 $a$。

证明：设东侧纵坐标在 $[y_1,y_2]$ 之间有一点 $b$ 可以到达西侧点 $c$ 且 $c \ne a$，那么路径 $c-d$ 肯定和路径 $a-y_1$ 或 $a-y_2$ 有交点。如果交点不是一个节点，那么不符合题目要求。如果交点是节点 $d$，那么存在路径 $a-d-b$。故这样的 $b$ 不存在。

所以对于每个西侧点，我们可以只需要求出来它能到达的东侧点中纵坐标最大的和最小的即可。

操作：先把东西两侧的点分别记录下来，按照纵坐标排序。从西边开始，一遍 $O(n)$ 搜索，标记掉谁都不能到达的东侧点并对剩下的东侧点依次标号。再建反图，由东侧向西侧做两遍 $O(n)$ 的搜索，一遍按照东侧点纵坐标从小到大，一遍从大到小，两遍搜索分别拿一个数组，将遇到的所有点都赋值为当前东侧点的编号。最后每个西侧点的答案就是两个数组的值之差再加一。

我写的深搜，代码还是比较简单的:
```cpp
#include<algorithm>
#include<cmath>
#include<cstdio>
#include<cstring>
#include<ctime>
#include<iomanip>
#include<iostream>
#include<list>
#include<map>
#include<queue>
#include<set>
#include<stack>
#include<string>
#include<vector>
#define ll long long
#define DBG(x) cout << #x << "=" << x << endl
#define inf 0x3f3f3f3f
#define mod 1000000007
#define N 300005
using namespace std;
template <typename T>
void read(T& x) {
    x = 0;
    ll t = 1;
    char ch;
    ch = getchar();
    while (ch < '0' || ch > '9') {
        if (ch == '-') {
            t = -1;
        }
        ch = getchar();
    }
    while (ch >= '0' && ch <= '9') {
        x = x * 10 + (ch - '0');
        ch = getchar();
    }
    x *= t;
}
template <typename T, typename... Args>
void read(T& first, Args&... args) {
    read(first);
    read(args...);
}
template <typename T>
void write(T y) {
    T x = y;
    if (x < 0) {
        putchar('-');
        x = -x;
    }
    if (x > 9) {
        write(x / 10);
    }
    putchar(x % 10 + '0');
}
template <typename T, typename... Ts>
void write(T arg, Ts... args) {
    write(arg);
    if (sizeof...(args) != 0) {
        putchar(' ');
        write(args...);
    }
}
int n,m,a,b,c,d,k,tot1,tot2,vis[N],cnt,up[N],down[N];
struct node{
	int x,y,id,cnt;
}l[N],r[N]; 
vector<int> ve[N],we[N];
bool cmp(node X,node Y){//要按照纵坐标从大到小输出答案
	return X.y>Y.y;
}
void dfs(int u){
	vis[u]=1;
	for(int i=0;i<ve[u].size();i++){
		int v=ve[u][i];
		if(vis[v]==1){
			continue;
		}
		dfs(v);
	}
}
void dfs2(int a[],int u,int k){
	a[u]=k;
	for(int i=0;i<we[u].size();i++){
		int v=we[u][i];
		if(a[v]!=0){
			continue;
		}
		dfs2(a,v,k);
	}
}
int main(){
	read(n,m,a,b);
	for(int i=1;i<=n;i++){
		read(c,d);
		if(c==0){
			l[++tot1].x=c;
			l[tot1].y=d;
			l[tot1].id=i;
		}
		if(c==a){
			r[++tot2].x=c;
			r[tot2].y=d;
			r[tot2].id=i;
		}
	}
	sort(l+1,l+1+tot1,cmp);
	sort(r+1,r+1+tot2,cmp);
	for(int i=1;i<=m;i++){
		read(c,d,k);
		if(k==2){
			ve[d].push_back(c);
			we[c].push_back(d);
		}
		ve[c].push_back(d);
		we[d].push_back(c);
	}
	for(int i=1;i<=tot1;i++){
		if(vis[l[i].id]==0){
			dfs(l[i].id);
		}
	}
	for(int i=1;i<=tot2;i++){
		if(vis[r[i].id]==1){
			r[i].cnt=++cnt;
		}
	}
	for(int i=1;i<=tot2;i++){
		if(vis[r[i].id]==0||down[r[i].id]!=0){
			continue;
		}
		dfs2(down,r[i].id,r[i].cnt);
	}
	for(int i=tot2;i>=1;i--){
		if(vis[r[i].id]==0||up[r[i].id]!=0){
			continue;
		}
		dfs2(up,r[i].id,r[i].cnt);
	}
	for(int i=1;i<=tot1;i++){
		if(up[l[i].id]==0||down[l[i].id]==0){//别忘了特判一下
			putchar('0');
			putchar('\n');
			continue;
		}
		write(up[l[i].id]-down[l[i].id]+1);
		putchar('\n');
	}
    return 0;
}
``````
