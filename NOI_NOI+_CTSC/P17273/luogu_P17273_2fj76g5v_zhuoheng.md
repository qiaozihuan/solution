好长的分讨题。        

---


首先观察子任务七的性质，这对正解很有启发性。           

这类题的套路就是和波峰波谷有关系。

玩一下性质，发现这个题 $K_i=2$ 的时候可以通过一个波峰或者波谷，卡住一个点，然后去移动另一个点。          

接着可以发现，操作的时候不会改变点之间的次序，即一开始若 $x_i\le x_j$，则操作多少次都仍然如此，不会改变符号方向。               

于是只需要关心左右端两个点。我们称为 $l,r$。   

对于一个波峰或者波谷，它只能向单边移动。我们称之为一个**节点**。     

**节点**分为向左的和向右的两种。若 $l,r$ 之间的没有节点或者均为向左和向右的，那么答案为1。       
否则只有一段向右的**节点**接上一段向左的**节点**的情况才有解。        
这种情况况做法和性质七大致相同。    

若 $l,r$ 向内的最近的一段单调区间的方向相同，有解。          

若 $l,r$ 会被两边最近的向里的两个**节点**卡住，也有解。否则需要判断 $l,r$ 到最近的两端的**节点**之间的距离关系，细节可看代码。
```cpp
#include<bits/stdc++.h>
#define ll long long
#define pii pair<int,int>
#define e_b emplace_back
#define p_b push_back
#define fir first
#define sec second
#define gc getchar
#define ios ios::sync_with_stdio(0),cin.tie(0)
using namespace std;
const int N=2e5+5,mod=1e9+7,inf=1e9;
int n,q,p[N];
int pr[N][2],sf[N][2];
bool f;
void initialize(std::vector<int> pp){
    n=pp.size();
    for(int i=0;i<n;i++){
        p[i]=pp[i];
        pr[i][0]=pr[i][1]=-1;
        sf[i][0]=sf[i][1]=-1;
    }
    int x=-1,y=0;pr[0][0]=x,pr[0][1]=y;
    for(int i=1;i<n;i++){ 
        if(p[i]>p[i-1]&&(i==n-1||p[i]>p[i+1])){
            if(i==n-1||p[i-1]<p[i+1])x=i;
            else y=i;
        }
        if(p[i]<p[i-1]&&(i==n-1||p[i]<p[i+1])){
            if(i==n-1||p[i-1]>p[i+1])x=i;
            else y=i;
        }
        pr[i][0]=x,pr[i][1]=y;
    }
    sf[n-1][0]=n-1,x=n-1,y=n+1;
    sf[n-1][1]=y;
    for(int i=n-2;i>=0;i--){ 
        if((!i||p[i]>p[i-1])&&p[i]>p[i+1]){
            if(!i||p[i-1]>p[i+1])y=i;
            else x=i;
        }
        if((!i||p[i]<p[i-1])&&p[i]<p[i+1]){
            if(!i||p[i-1]<p[i+1])y=i;
            else x=i;
        }
        sf[i][0]=x,sf[i][1]=y;
    }
}
bool exists_program(std::vector<int> x){
    int l=*x.begin(),r=*prev(x.end());
    if(sf[l][1]>r||pr[r][0]<l)return 1;
    else if(sf[l][0]<pr[r][1])return 0;
    else{
        if((p[l+1]>p[l])==(p[r]<p[r-1]))return 1;
        else{
            if(pr[l][1]>pr[l][0])return 1;
            else if(sf[r][0]<sf[r][1])return 1;
            else{
                // 距离条件
                int a1=(max(pr[l][0],pr[l][1])!=-1)?l-max(pr[l][0],pr[l][1]):inf;
                int b1=(max(pr[r][0],pr[r][1])!=-1)?r-max(pr[r][0],pr[r][1]):inf;
                int a2=(min(sf[l][0],sf[l][1])!=n+1)?min(sf[l][0],sf[l][1])-l:inf;
                int b2=(min(sf[r][0],sf[r][1])!=n+1)?min(sf[r][0],sf[r][1])-r:inf;
                return (a1>b1||a2<b2）;
                
            }
        }
    }
}
```
