# [SNCPC2019]Paper-cutting
此篇题解为笔者第一篇题解

NOIp 前写题解意图于 RP++

难得一见的好题，赞。
##  前置知识
[Manacher](https://www.luogu.com.cn/problem/P3805)

[BFS 找连通块](https://www.luogu.com.cn/problem/P1596)

[二维单调队列](https://www.luogu.com.cn/problem/P2216)（仅思想）
## 分析
> 简要题意
>> 给定一 01 矩阵，以缝隙为对称轴的区块可以对折，对折后保留大的一部分，求最少的 0 连通块为多少？

首先观察样例，发现能对折的，两边区块轴对称 ~~（废话）~~ 。也就是说，如果有一块区域能横着对折，那么它的每一横行都将是偶回文串（不妨将这种区块称作“偶回文区块”），且对称轴到短的一边的长度，刚好是以对称轴为回文中心的所有最长偶回文串中，最短的那一个的长度的一半。（此处建议结合样例理解）

回忆寻找回文的算法，想到 Manacher ，但 Manacher 是序列上的算法，这里又该如何解决呢？

此题涉及 Manacher 算法的扩展应用:

$$\color{purple}{「二维Manacher」}$$

借鉴并运用二维单调队列的思想，我们只要分别对横行和竖列分别做 Manacher ，最后整合信息即可得出答案。

具体地说，横竖开一个 Manacher 数组，横 Manacher 对每一横行分别拉一遍，竖列同理。

由此，我们得到了本题的做法。

每次对横行和竖列做 Manacher ，同时更新另外开的两个偶回文最小值数组数组答案，最终即可得到整个横竖区块的“偶回文区块”

注意到数据范围 $1 \leq n \times m \leq 10^6$ 矩阵最大面积固定，但 $n, m$ 长度不固定。故须使用 vector 来动态调整大小，储存 01 矩阵。

得到“偶回文区块”后，就可以开始对折了，稍加思索，发现一张纸可能可以从上下左右四个方向对折，所以我们要根据四方的“偶回文区块”不断对折，最终会得到一个子矩阵，它的 0 连通块数将最少（证明见后）

找出子矩阵后，用 BFS 进行 0 连通块的计数，得出答案。

综上，此题做法，大致可分三个部分：

1. SEE（寻找“回文区块”,得出“偶回文区块”）
2. FOLD（折叠，即缩小矩阵,找出最终的子矩阵）
3. CUT（剪纸，即数子矩阵内 0 连通块个数）

## 疑难与解答
***以下结论皆从简论证***

$Q_1$ : 对折是否可能会增加 0 的连通块？

$A_1$ : 不可能，对折后 0 的连通块只会减少或不变（单调不增）。

- 考虑如下数据

$$
\begin{matrix}
\begin{matrix}
0 & 1 & 1 & 0\\
1 & 0 & 0 & 1\\
\end{matrix}
& \rightarrow &
\begin{matrix}
0 & 1\\
1 & 0\\
\end{matrix}\\
\color{green}{3} & \ & \color{red}{2}
\end{matrix}
$$

- 分类讨论

$\because$ 当 0 连通块越过对称轴时，对折后仍保留了半边，数量不变。

$\because$ 当 0 连通块分布在对称轴两边，对折后只保留了半边，数量减半。

$\therefore$ 综上所述，对折一定不会比不对折劣。

$Q_2$ : 若有一大对称的区块，在其边缘有一小的对称区块，先折小还是先折大有区别吗？

$A_2$ : 没有区别，最终结果是唯一的。

- 考虑如下数据

$$
\begin{matrix}
\begin{matrix}
1 & 0 & 1 & 1 & 0 & 0 & 1 & 1 & 0\\
0 & 1 & 0 & 0 & 1 & 1 & 0 & 0 & 1\\
0 & 1 & 1 & 1 & 1 & 1 & 1 & 1 & 1\\
1 & 0 & 1 & 1 & 0 & 0 & 1 & 1 & 0 
\end{matrix}
& {\rightarrow}{折大} &
\begin{matrix}
1 & 0 & 1 & 1 & 0\\
0 & 1 & 0 & 0 & 1\\
0 & 1 & 1 & 1 & 1\\
1 & 0 & 1 & 1 & 0
\end{matrix}\\
折小 \downarrow & &折小\downarrow\\
\begin{matrix}
1 & 0 & 1 & 1 & 0 & 0 & 1\\
0 & 1 & 0 & 0 & 1 & 1 & 0\\
0 & 1 & 1 & 1 & 1 & 1 & 1\\
1 & 0 & 1 & 1 & 0 & 0 & 1 
\end{matrix}
& {\rightarrow}{折大} &
\begin{matrix}
1 & 0 & 1\\
0 & 1 & 0\\
0 & 1 & 1\\
1 & 0 & 1
\end{matrix}
\end{matrix}
$$

可以发现，先折大还是先折小其实是不影响最终结果的。

- 为什么？

从简论证，因为小的对称区块实际上包括在大的对称区块里，若这边折了实际上就相当于另外一边不用折了，同时大对称轴缩短。换句话说，当我们折叠了小对称轴时，实际上就相当于已经将小的一部分先“折”过去了。

$Q_3$ : 如横竖都可对折，先折横还是先折竖有影响吗？

$A_3$ : 没有影响，最终结果是唯一的。

- 考虑如下数据

$$
\begin{matrix}
\begin{matrix}
0 & 1 & 1 & 0\\
1 & 0 & 0 & 1\\
1 & 0 & 0 & 1\\
0 & 1 & 1 & 0 
\end{matrix}
& {\rightarrow}{折横} &
\begin{matrix}
0 & 1\\
1 & 0\\
1 & 0\\
0 & 1
\end{matrix}\\
折竖 \downarrow & &折竖\downarrow\\
\begin{matrix}
0 & 1 & 1 & 0\\
1 & 0 & 0 & 1\\ 
\end{matrix}
& {\rightarrow}{折横} &
\begin{matrix}
0 & 1\\
1 & 0
\end{matrix}
\end{matrix}
$$

可以发现，先折横还是先折竖不影响最终结果的。

- 为什么？

这是。可以与向量的线性无关类比，无论其中一维怎么操作，也无法“替代”另一维的操作。

$Q_{3引}$ : 似乎还可以得到 $\begin{matrix}1 & 0\\0 & 1 \end{matrix}$ ，是否违背 $A_3$ ？

$A_{3引}$ : 注意此处所言“最终结果是唯一的”指不同操作得到的最终连通块是全等的（通过一定的翻转和旋转后重合），请有所区别。

## 代码实现细节

1. 注意 vector 的使用（ FAQ : 越界？大小？）
2. **Manacher 的答案数组每次要置零** （因为这个被[卡](https://www.luogu.com.cn/record/135405790)了一天）
3. Manacher 的答案与字符数组都要开两倍
4. 多测清空
5. 注意对折时指针与下标是否计算正确
6. vis 数组要按大小清空，否则 [#2 TLE](https://www.luogu.com.cn/record/135627797)

## LET'S FOLD&CUT!

时间复杂度 $O(TNM)$

```cpp
#include <bits/stdc++.h>
using namespace std;
const int INF=0x3f3f3f3f;
const int M=1e6+10;

int t,n,m,ans,up,down,lef,rig;
int dx[4]={1,0,-1,0},
	dy[4]={0,-1,0,1};
bool vis[M];
char c,cs[M<<1],rs[M<<1];
int col[M<<1],row[M<<1],cmin[M],rmin[M];
vector< vector<char> > paper;
string s;

struct pos{
	int x,y;
	pos(int a=0,int b=0){x=a,y=b;}
	bool law(){return x>=up and x<=down and y>=lef and y<=rig;}
	int has(){return (x-1)*m+y;}
};
queue<pos> q;

void bfs(int x,int y){
	q.push(pos(x,y));
	pos u,v;
	while(!q.empty()){
		u=q.front();
		q.pop();
		if(vis[u.has()])continue;
		vis[u.has()]=1;
		for(int i=0;i<4;i++){
			v=pos(u.x+dx[i],u.y+dy[i]);
			if(v.law() and paper[v.x][v.y]=='0' and !vis[v.has()]){
				q.push(v);
			}
		}
	}
}

int main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>t;
	while(t--){
		memset(vis,0,sizeof(bool)*(n*m+1));
		cin>>n>>m;
		paper.resize(n+1);
		up=1,down=n,lef=1,rig=m;
		for(int i=1;i<m;i++)cmin[i]=INF;
		for(int i=1;i<n;i++)rmin[i]=INF;
		cs[0]='#',cs[1]='|',cs[2*m+2]='@';
		int r=0,mid=0;
		for(int i=1;i<=n;i++){
			cin>>s;
			paper[i].resize(m+1);
			for(int j=1;j<=m;j++)
				cs[2*j]=paper[i][j]=s[j-1],cs[2*j+1]='|';
			r=0,mid=0;
			for(int j=1;j<=2*m+1;j++){
				col[j]=0;
				if(j<=r)col[j]=min(col[(mid<<1)-j],r-j+1);
				while(cs[j-col[j]]==cs[j+col[j]])col[j]++;
				if(col[j]+j>r)r=col[j]+j-1,mid=j;
				if(j>=3 and j<2*m and cs[j]=='|')cmin[j/2]=min(cmin[j/2],col[j]);
			}
		}
		rs[0]='#',rs[1]='|',rs[2*n+2]='@';
		for(int i=1;i<=m;i++){
			r=0,mid=0;
			for(int j=1;j<=n;j++)
				rs[2*j]=paper[j][i],rs[2*j+1]='|';
			for(int j=1;j<=2*n+1;j++){
				row[j]=0;
				if(j<=r)row[j]=min(row[(mid<<1)-j],r-j+1);
				while(rs[j-row[j]]==rs[j+row[j]])row[j]++;
				if(row[j]+j>r)r=row[j]+j-1,mid=j;
				if(j>=3 and j<2*n and rs[j]=='|')rmin[j/2]=min(rmin[j/2],row[j]);
			}
		}
		for(int i=1;i<m;i++)cmin[i]>>=1;
		for(int i=1;i<n;i++)rmin[i]>>=1;
		for(int i=1;i<m;i++)
			if(i-cmin[i]+1<=lef)
				lef=i+1;
		for(int i=m-1;i>=lef;i--)
			if(min(i+cmin[i],(i-lef)+i)>=rig)
				rig=i;
		for(int i=1;i<n;i++)
			if(i-rmin[i]+1<=up)
				up=i+1;
		for(int i=n-1;i>=up;i--)
			if(min(i+rmin[i],(i-up)+i)>=down)
				down=i;
		ans=0;
		for(int i=up;i<=down;i++){
			for(int j=lef;j<=rig;j++){
				if(paper[i][j]=='0' and !vis[(i-1)*m+j]){
					bfs(i,j);
					ans++;
				}
			}
		}
		cout<<ans<<'\n';
	}
	return 0;
}
```

祝诸君 $\color{yellow}{NOIp\ RP++}$ ! ^^
