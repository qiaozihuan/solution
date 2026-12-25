[传送门](https://www.luogu.com.cn/problem/P1277)

## 题面

有一个未知的 $4 \times 4$ 的拼盘 $M$，它的每个元素都是正整数。给出 $4$ 行元素的总和，$4$ 列元素的总和以及两条对角线元素总和。另外还给出了拼盘中任意 $4$ 个位置的元素值，它们的位置在输入文件中给定。

编写一个程序求出拼盘中另外 $12$ 个位置的正整数的值，要求这些元素的行之和，列之和以及对角线之和与输入文件中给定的值相一致。

## 思路

这一道题目类似于八皇后，不过暴力肯定会超时间。

我们可以对每一个格子预处理出它的最大可填值，

例如样例：

| $\colorbox{yellow}{\textcolor{black}{66}}$ | $\colorbox{red}{\textcolor{white}{157}}$ | $\colorbox{red}{\textcolor{white}{93}}$ | $\colorbox{red}{\textcolor{white}{144}}$ | $\colorbox{red}{\textcolor{white}{168}}$ |
| :----------------------------------------: | :--------------------------------------: | :-------------------------------------: | :--------------------------------------: | :--------------------------------------: |
|  $\colorbox{red}{\textcolor{white}{130}}$  |                                          |                   15                    |                                          |                                          |
|  $\colorbox{red}{\textcolor{white}{120}}$  |                                          |                                         |                                          |                    49                    |
|  $\colorbox{red}{\textcolor{white}{172}}$  |                                          |                                         |                    16                    |                                          |
|  $\colorbox{red}{\textcolor{white}{140}}$  |                    33                    |                                         |                                          |                                          |
| $\colorbox{blue}{\textcolor{yellow}{195}}$ |                                          |                                         |                                          |                                          |

的最大可填值则为：

| $\textcolor{black}{50}$  |            X            | $\textcolor{black}{115}$ | $\textcolor{black}{115}$ |
| :----------------------: | :---------------------: | :----------------------: | :----------------------: |
| $\textcolor{black}{71}$  | $\textcolor{black}{50}$ | $\textcolor{black}{71}$  |            X             |
| $\textcolor{black}{124}$ | $\textcolor{black}{78}$ |            X             | $\textcolor{black}{119}$ |
|            X             | $\textcolor{black}{78}$ | $\textcolor{black}{107}$ | $\textcolor{black}{50}$  |

我们将所有的最大可填值先预处理出来：
```c++
//棋盘
int puzzle[4][4];
//行列总和
int row[4],column[4];
//对角线总和
int diagonal[2];
//行内最小
for(int i=0;i<4;i++) {
    int sum = row[i];
    for(int j=0;j<4;j++) {
        sum-=puzzle[i][j];
    }
    for(int j=0;j<4;j++) {
        minx[i][j]=sum;
    }
    row[i] = sum;
}
//列内最小
for(int j=0;j<4;j++) {
    int sum = column[j];
    for(int i=0;i<4;i++) {
        sum-=puzzle[i][j];
    }
    for(int i=0;i<4;i++) {
        minx[i][j]=min(sum,minx[i][j]);
    }
    column[j] = sum;
}
//对角线最小
{
    diagonal[0] = diagonal[0]-(puzzle[0][0]+puzzle[1][1]+puzzle[2][2]+puzzle[3][3]);
    diagonal[1] = diagonal[1]-(puzzle[0][3]+puzzle[1][2]+puzzle[2][1]+puzzle[3][0]);
    //主对角线
    for(int i=0;i<4;i++) {
        minx[i][i]=min(diagonal[0],minx[i][i]);
        if(puzzle[i][i]) {
            numd[0]--;
        }
    }
    //副对角线
    for(int i=0;i<4;i++) {
        minx[i][3-i]=min(diagonal[1],minx[i][3-i]);
        if(puzzle[i][3-i]) {
            numd[1]--;
        }
    }
}
//生成序列
for(int i=0;i<4;i++) {
    for(int j=0;j<4;j++) {
        if(!puzzle[i][j]) {
            vec.push_back(Node{i,j,minx[i][j]});
        }
        else {
            numr[i]--;
            numc[j]--;
        }
    }
}
```
排个序：

````c++
struct Node{
    int x,y;
    int maxValue;
}
bool cmp(Node x,Node y){
    return x.maxValue<y.maxValue;
}
sort(vec.begin(),vec.end(),cmp);
````

接下来写 DFS 部分。我们将 DFS 的 $(x,y)$​ 改成 vec 中的下标，这样总是可以在最小的范围内找到答案。

我们可以再设置一个 maxValue 来存储当前格子可能的最大值（别问，问就是格子是动态的）。

```c++
int maxValue = min(min(vec[k].maxValue,row[x]),column[y]);
maxValue = min(maxValue,diagonal[flag]);
```

为了防止在最后检验答案时出幺蛾子，我们可以采取局部检验方法——在一行，一列或一个对角线满了时候，检查一下值是否等于。

```c++
//每一行的剩余格子数
int numr[4];
//每一列的剩余格子数
int numc[4];
//主副对角线的剩余格子数
int numd[4];
//说明当前是哪个对角线上的格子
int flag;

if(numr[x]==0 && row[x]!=0) {
    //这一块内容是回溯用的
    puzzle[x][y] = 0;
    row[x]+=i;
    column[y]+=i;
    diagonal[flag]+=i;
   	//尝试下一个值
    continue;
}
if(numc[y]==0 && column[y]!=0){
    puzzle[x][y] = 0;
    row[x]+=i;
    column[y]+=i;
    diagonal[flag]+=i;
    continue;
}
if(numd[flag] == 0 && diagonal[flag]!=0) {
    puzzle[x][y] = 0;
    row[x]+=i;
    column[y]+=i;
    diagonal[flag]+=i;
    continue;
}
```

最后检查并输出就好了：

```c++
bool check(){
    for(int i=0;i<4;i++)if(row[i])return false;
    for(int i=0;i<4;i++)if(column[i])return false;
    for(int i=0;i<2;i++)if(diagonal[i])return false;
    return true;
}

if(k==vec.size()) {
	if(!check())return;
	for(int i=0;i<4;i++) {
		for(int j=0;j<4;j++) {
			cout<<puzzle[i][j]<<' ';
		}
	cout<<endl;
	}
	exit(0);
}
```

## 完整代码

```c++
#include <bits/stdc++.h>

using namespace std;

//行,列,主副对角线
int row[4], column[4],diagonal[2];
int puzzle[4][4];
int minx[4][4];
//每一空行的格子数
int numr[4] = {4,4,4,4};
//每一列的格子数
int numc[4] = {4,4,4,4};
//主副对角线的格子数
int numd[2] = {4,4};
struct Node {
    int x, y;
    int maxValue;
};
vector<Node>vec;
bool cmp(const Node x, const Node y) {
    return x.maxValue < y.maxValue;
}
bool check(){
    for(int i=0;i<4;i++)if(row[i])return false;
    for(int i=0;i<4;i++)if(column[i])return false;
    for(int i=0;i<2;i++)if(diagonal[i])return false;
    return true;
}
int checkPos(int x,int y) {
    if(x==y)return 0;
    if(x==3-y)return 1;
    return -1;
}
//表示当前遍历哪个格子
void dfs(int k) {
    if(k==vec.size()) {
        if(!check())return;
        for(int i=0;i<4;i++) {
            for(int j=0;j<4;j++) {
                cout<<puzzle[i][j]<<' ';
            }
            cout<<endl;
        }
        exit(0);
    }
    const int x = vec[k].x;
    const int y = vec[k].y;
    const int flag = checkPos(x,y);

    int maxValue = min(min(vec[k].maxValue,row[x]),column[y]);

    if(flag==-1) {
        numr[x]--;
        numc[y]--;
        for(int i=maxValue;i>=1;i--) {
            puzzle[x][y] = i;
            row[x]-=i;
            column[y]-=i;
            if(numr[x]==0 && row[x]!=0){
                puzzle[x][y] = 0;
                row[x]+=i;
                column[y]+=i;
                continue;
            }
            if(numc[y]==0 && column[y]!=0){
                puzzle[x][y] = 0;
                row[x]+=i;
                column[y]+=i;
                continue;
            }
            dfs(k+1);
            puzzle[x][y] = 0;
            row[x]+=i;
            column[y]+=i;
        }
        numr[x]++;
        numc[y]++;
    }
    else {
        numr[x]--;
        numc[y]--;
        numd[flag]--;
        maxValue = min(maxValue,diagonal[flag]);
        for(int i=maxValue;i>=1;i--) {
            puzzle[x][y] = i;
            row[x]-=i;
            column[y]-=i;
            diagonal[flag]-=i;
            if(numr[x]==0 && row[x]!=0) {
                puzzle[x][y] = 0;
                row[x]+=i;
                column[y]+=i;
                diagonal[flag]+=i;
                continue;
            }
            if(numc[y]==0 && column[y]!=0){
                puzzle[x][y] = 0;
                row[x]+=i;
                column[y]+=i;
                diagonal[flag]+=i;
                continue;
            }
            if(numd[flag] == 0 && diagonal[flag]!=0) {
                puzzle[x][y] = 0;
                row[x]+=i;
                column[y]+=i;
                diagonal[flag]+=i;
                continue;
            }
            dfs(k+1);
            puzzle[x][y] = 0;
            row[x]+=i;
            column[y]+=i;
            diagonal[flag]+=i;
        }
        numr[x]++;
        numc[y]++;
        numd[flag]++;
    }

}
int main() {
    for(int i=0;i<4;i++)cin>>row[i];
    for(int i=0;i<4;i++)cin>>column[i];
    for(int i=0;i<2;i++)cin>>diagonal[i];
    for(int i=0;i<4;i++) {
        int x,y,value;
        cin>>x>>y>>value;
        puzzle[x][y]=value;
    }
    //行内最小
    for(int i=0;i<4;i++) {
        int sum = row[i];
        for(int j=0;j<4;j++) {
            sum-=puzzle[i][j];
        }
        for(int j=0;j<4;j++) {
            minx[i][j]=sum;
        }
        row[i] = sum;
    }
    //列内最小
    for(int j=0;j<4;j++) {
        int sum = column[j];
        for(int i=0;i<4;i++) {
            sum-=puzzle[i][j];
        }
        for(int i=0;i<4;i++) {
            minx[i][j]=min(sum,minx[i][j]);
        }
        column[j] = sum;
    }
    //对角线最小
    {
        diagonal[0] = diagonal[0]-(puzzle[0][0]+puzzle[1][1]+puzzle[2][2]+puzzle[3][3]);
        diagonal[1] = diagonal[1]-(puzzle[0][3]+puzzle[1][2]+puzzle[2][1]+puzzle[3][0]);
        for(int i=0;i<4;i++) {
            minx[i][i]=min(diagonal[0],minx[i][i]);
            if(puzzle[i][i]) {
                numd[0]--;
            }
        }
        for(int i=0;i<4;i++) {
            minx[i][3-i]=min(diagonal[1],minx[i][3-i]);
            if(puzzle[i][3-i]) {
                numd[1]--;
            }
        }
    }
    //生成序列
    for(int i=0;i<4;i++) {
        for(int j=0;j<4;j++) {
            if(!puzzle[i][j]) {
                vec.push_back(Node{i,j,minx[i][j]});
            }
            else {
                numr[i]--;
                numc[j]--;
            }
        }
    }
    sort(vec.begin(),vec.end(),cmp);
    dfs(0);
    return 0;
}
```
