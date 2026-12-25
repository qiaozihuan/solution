### Solution

考虑从小情况开始推。

![](https://cdn.luogu.com.cn/upload/image_hosting/103z4y7n.png)

这是一种最基础的情况，要保证相邻格子颜色不同。根据题目意思，这样的正方形在下一层并为黑色。否则会合并为白色。

![](https://cdn.luogu.com.cn/upload/image_hosting/wyjyc68f.png)
![](https://cdn.luogu.com.cn/upload/image_hosting/vy7435fk.png)

我们发现形如这样的两个蓝色小正方形会合并成黑色，而两个黄色小正方形会合并为白色。这时再合并就转化为了最基础的情况。

发现把这种合并倒过来就是在拆一条对角线，不妨钦定当前考虑的是左上角到右下角的对角线。对于每一个询问的格子，我们可以把它看作一个正方形的左上角。如果对角线的长度不小于 $h+1$，那么左上角对应的第 $h$ 层的位置为黑色，否则为白色。

考虑对于一个正方形哪些位置是可以确定的。对于一个对角线上且不为左上角和右下角的点 $(x,y)$，手推一下发现与它八联通的点中一定与它颜色相同的点有且只有 $(x-1,y-1),(x+1,y+1)$，剩下的点一定与它不同。这样只有对角线影响到的位置是可以确定的。

我们可以将其归纳成这样：

```
abb???
babb??
bbabb?
?bbabb
??bbab
???bba
```
其中字符 $a,b\in\{0,1\}$ 且 $a\neq b$。

对于两种颜色，可以倒着边判八联通颜色边预处理出来每个点 $(i,j)$ 向左下和右下可以延伸的长度 $\mathrm{DL}_{i,j}$ 和 $\mathrm{DR}_{i,j}$。在询问 $(h,x,y)$ 时，不能简单地判断 $h+1\le \mathrm{DR}_{x,y}$ 和 $h+1\le \mathrm{DL}_{x,y+h}$，因为对于左上角的八联通点集里包含了正方形外的点。所以判断 $h\le \mathrm{DR}_{x+1,y+1}$ 和 $h\le \mathrm{DL}_{x+1,y+h-1}$ 以及剩余的三个位置即可。

### Code

```cpp
/* ChongYun */
#include<bits/stdc++.h>
using namespace std;
const int N=5005;
short mp[N][N],DL[N][N][2],DR[N][N][2];
void init(int n,vector<string> Mp){
	for(int i=1;i<=n;++i) 
        for(int j=1;j<=n;++j) mp[i][j]=Mp[i-1][j-1]-'0';
	for(int i=1;i<=n;++i) 
        for(int j=1;j<=n;++j) DL[i][j][mp[i][j]]=DR[i][j][mp[i][j]]=1;
	for(int i=n;i>=1;--i) 
        for(int j=1;j<=n;++j) 
            for(int c=0;c<2;++c) if(mp[i][j]==c&&(i==n||mp[i+1][j]!=c)&&(j==1||mp[i][j-1]!=c)&&(i==1||j==1||mp[i-1][j-1]!=c)&&(i==n||j==n||mp[i+1][j+1]!=c)) DL[i][j][c]=DL[i+1][j-1][c]+1;
	for(int i=n;i>=1;--i) 
        for(int j=n;j>=1;--j) 
            for(int c=0;c<2;++c) if(mp[i][j]==c&&(i==n||mp[i+1][j]!=c)&&(j==n||mp[i][j+1]!=c)&&(i==n||j==1||mp[i+1][j-1]!=c)&&(i==1||j==n||mp[i-1][j+1]!=c)) DR[i][j][c]=DR[i+1][j+1][c]+1;
    return ;
}
bool query(int h,int x,int y){
	++x,++y;
	return (!mp[x][y]&&mp[x+1][y]&&mp[x][y+1]&&DR[x+1][y+1][0]>=h)||(!mp[x][y+h]&&mp[x][y+h-1]&&mp[x+1][y+h]&&DL[x+1][y+h-1][0]>=h)||(mp[x][y]&&!mp[x+1][y]&&!mp[x][y+1]&&DR[x+1][y+1][1]>=h)||(mp[x][y+h]&&!mp[x][y+h-1]&&!mp[x+1][y+h]&&DL[x+1][y+h-1][1]>=h);
}
```
