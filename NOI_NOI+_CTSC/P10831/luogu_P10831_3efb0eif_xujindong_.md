考虑一个增量法，初始取 $5$ 个点两两问解出一个团，然后不断求一个点和团内点的边，然后加入团。

假设加入 $i$，设 $b_j$ 为 $i$ 和团内点 $j$ 有没有边，因为团内边已知，问题简化为每次可以问出一个 $b_j+b_k$。若 $b_j+b_k$ 是 $0$ 或 $2$，可以确定 $b_j,b_k$。否则知道了 $b_j$，就能知道 $b_k=1-b_k$，可以将 $j,k$ 缩成一个点。每次有一半的概率确定两条边，一半的概率确定一条边，期望询问 $1.5m$，符合要求。只需随机打乱增量顺序。

corner case 是最后只剩一个点的 $b$ 无法确定，假如有点 $del$ 已经确定，可以询问 $w(i,j,del)-a_{i,del}-a_{j,del}$。否则这个点是由整个团缩起来而成的，至少大 $5$，可以找出这个点内一个 $b_j=b_k$，询问 $\frac{w(i,j,k)-a_{j,k}}2$。具体实现可以从右往左扫一遍，问出 $1$ 就将 $j$ 并到 $j+1$，可以只记一下上一个 $2$ 在什么位置，问出 $2$ 就能确定中间一段点的连边。

```cpp
#include<bits/stdc++.h>
using namespace std;
int p[105],temp[10][10][10];
bool a[105][105],b[105][105];
int query(int a,int b,int c){
  cout<<"? "<<a<<' '<<b<<' '<<c<<'\n',fflush(stdout);
  int t;
  return cin>>t,t;
}
int main(){
  for(int i=1;i<=100;i++)p[i]=i;
  srand(time(0)),random_shuffle(p+1,p+101);
  for(int i=1;i<=5;i++)for(int j=i+1;j<=5;j++)for(int k=j+1;k<=5;k++)temp[i][j][k]=query(p[i],p[j],p[k]);
  for(int s=0;s<1<<10;s++){
    for(int i=0,now=s;i<5;i++)for(int j=i+1;j<5;j++,now>>=1)a[i+1][j+1]=now&1;
    for(int i=1;i<=5;i++)for(int j=i+1;j<=5;j++)for(int k=j+1;k<=5;k++)if(temp[i][j][k]!=a[i][j]+a[j][k]+a[i][k])goto tag;
    break;
    tag:;
  }
  for(int i=6;i<=100;i++){
    for(int j=1,l=1,del=0;j<i;){
      if(j==i-1){
        if(del)a[j][i]=query(p[i],p[j],p[del])-a[del][j]-a[del][i];
        else a[j][i]=query(p[i],p[j],p[j-2])-a[j-2][j];
        for(int k=j-1;k>=l;k--)a[k][i]=!a[k+1][i];
        break;
      }
      int num=query(p[i],p[j],p[j+1])-a[j][j+1];
      if(num==0||num==2){
        a[j][i]=a[j+1][i]=num;
        for(int k=j-1;k>=l;k--)a[k][i]=!a[k+1][i];
        del=j,l=j+2,j+=2;
      }
      else j++;
    }
  }
  for(int i=1;i<=100;i++)for(int j=i+1;j<=100;j++)b[p[i]][p[j]]=b[p[j]][p[i]]=a[i][j];
  cout<<"!\n";
  for(int i=1;i<=100;i++,putchar('\n'))for(int j=1;j<=100;j++)cout<<b[i][j];
  return putchar('\n'),fflush(stdout),0;
}
```
