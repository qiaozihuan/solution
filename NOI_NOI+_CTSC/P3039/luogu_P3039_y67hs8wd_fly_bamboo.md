## 题意
一个二维平面上有 $n$ 个点，要求从点 $1$，出发，每次走到编号加一的点，到点 $n$ 时再走回点 $1$，的最短路径（曼哈顿距离），要求除了点 $1$ 不能重复经过其他点。  
## 思路
很明显这是哈密尔顿回路~~吗？~~，但找不到匹配的算法，我们就换个角度思考：  
![](https://cdn.luogu.com.cn/upload/image_hosting/mywv582z.png)  
学过小奥都知道，图中的绿色路径是可以通过平移变成红色路径的，也就是说；两条距离相等，所以为了方便，我们就直接处理红色路径。  
为了最短，我们要么直接走最短的曼哈顿距离，要么有点挡住了，我们就绕着他的边缘走。  
对于这个边缘就很好处理了，我们把每个点上下左右的点都拿出来，最多 $500$ 个，然后建边我们就可以判断有没有一个边缘点，使得我可以最多拐一次弯，先直走到这个边缘点，再拐弯直接到目标点，找到了，那么这两个点的最短路径就是他们的曼哈顿距离了，找不到，我们就先默认没有。  
接着，$500$ 个点的最短路算法，你想到了什么？Floyd！  
所以我们把这些点拿出来做一遍全源最短路，但我们的中转点只能是我们的边缘点哦！最后处理两个点的距离和就行了。  
注意：为了防止边缘点的重复，我们用集合来维护每个点是否出现过。  
别看我说的这么轻描淡写，这个思路想到还是很难的。  
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
struct node
{
    int x,y;
    bool operator <(const node &f) const
    {
        if(x==f.x) return y>f.y;
        return x>f.x;//记得重载，我用的结构体
    }
};
set<node> s;
node pos[505];//空间要开大
int dp[505][505];
int n,top;
bool check(int i,int j)
{
    bool vis1=false,vis2=false;
    for(int k=1;k<=n;k++)
    {
        if(k==i||k==j) continue;
        if((pos[k].x==pos[i].x&&pos[k].y>=min(pos[i].y,pos[j].y)&&pos[k].y<=max(pos[i].y,pos[j].y))||(pos[k].y==pos[j].y&&pos[k].x>=min(pos[i].x,pos[j].x)&&pos[k].x<=max(pos[i].x,pos[j].x)))//判断有没有一个点可以使我只拐一次弯
        {
            vis1=true;
        }
        if((pos[k].y==pos[i].y&&pos[k].x>=min(pos[i].x,pos[j].x)&&pos[k].x<=max(pos[i].x,pos[j].x))||(pos[k].x==pos[j].x&&pos[k].y>=min(pos[i].y,pos[j].y)&&pos[k].y<=max(pos[i].y,pos[j].y)))//前面是先横后竖，这里是先竖后横
        {
            vis2=true;
        }
    }
    return vis1==false||vis2==false;
}
void floyd()
{
    for(int k=n+1;k<=top;k++)
    {
        for(int i=1;i<=top;i++)
        {
            for(int j=1;j<=top;j++) dp[i][j]=min(dp[i][j],dp[i][k]+dp[k][j]);//Floyd板子
        }
    }
    return;
}
signed main()
{
    cin>>n;
    for(int i=1;i<=n;i++) cin>>pos[i].x>>pos[i].y,s.insert({pos[i].x,pos[i].y});
    top=n;
    for(int i=1;i<=n;i++)
    {
        pos[top+1]={pos[i].x-1,pos[i].y};
        if(s.count(pos[top+1])==0) s.insert(pos[top+1]),top++;//四个方向，代码很丑，不要介意
        pos[top+1]={pos[i].x+1,pos[i].y};
        if(s.count(pos[top+1])==0) s.insert(pos[top+1]),top++;
        pos[top+1]={pos[i].x,pos[i].y-1};
        if(s.count(pos[top+1])==0) s.insert(pos[top+1]),top++;
        pos[top+1]={pos[i].x,pos[i].y+1};
        if(s.count(pos[top+1])==0) s.insert(pos[top+1]),top++;
    }
    for(int i=1;i<=top;i++)
    {
        for(int j=1;j<=top;j++)
        {
            if(check(i,j))
            {
                dp[i][j]=abs(pos[i].x-pos[j].x)+abs(pos[i].y-pos[j].y);//曼哈顿距离
            }
            else dp[i][j]=1e18;
        }
    }
    floyd();
    int sum=dp[n][1];
    if(dp[n][1]>=1e17)
    {
        cout<<-1;//特判无解情况
        return 0;
    }
    for(int i=1;i<n;i++)
    {
        if(dp[i][i+1]>=1e17)
        {
            cout<<-1;
            return 0;
        }
        else
        {
            sum+=dp[i][i+1];
        }
    }
    cout<<sum;
    return 0;
}
```
