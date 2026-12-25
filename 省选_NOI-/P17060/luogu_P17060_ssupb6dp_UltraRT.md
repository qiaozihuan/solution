## 题目大意

给定之前 $g-1$ 次猜测及其反馈，要求输出任意一个可能是隐藏单词的、长度为 $\ell$ 的字符串。

反馈规则如下：

- `G`：该位置字母正确。
- `Y`：该字母在隐藏单词中，但位置不对。
- `B`：该字母在隐藏单词中已经用尽。

现请你求出一个任意合法的最后一猜。

## 分析

注意到一条关键规则：

> 绿色先放，黄色再从左到右放，剩余的多余字母才标黑。

因此对于每一次猜测，如果没有黑色，则一个字母出现的下界为绿色与黄色的和；如果含有黑色，则这个字母出现的次数刚好为绿色与黄色的和。对每次猜测累加，就可以得到每个字母 $j$ 出现次数的约束 $[L_j, R_j]$。

但是光记录个数还不够，必须要记录字母是否可以被放置到一个位置上。对于一次猜测的一个位置 $i$，若为绿色则位置 $i$ 必须放置该字母。若为黄色或黑色则位置 $i$ 不能放置该字母。因此我们记 bool 数组 $allow_{i,j}$ 表示位置 $i$ 是否允许放字母 $j$，并遍历求出此数组。

因此现在问题变成了给每个位置 $i$ 分配一个字母 $j$，并满足 $allow$ 数组的条件，使得每个字母 $j$ 的总出现次数落在 $[L_j, R_j]$ 内。

这是一个二分图匹配问题，因为有上下界，所以是一个典型的 **有源汇上下界可行流**。

因此建图如下：

将节点分为起终点，$26$ 个字母节点和 $\ell$ 个位置节点。

- 从起点 $s$ 向字母节点 $j$ 连边权为 $[L_j, R_j]$ 的边。
- 从字母节点 $j$ 向位置节点 $i$ 连边权为 $allow_{i,j}$ 的边。
- 从位置节点 $i$ 向终点 $t$ 连边权为 $1$ 的边。

跑有源汇上下界可行流即可。

## 实现
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
const int AB=26,LENGTH=510,N=1e3+10,M=5e4+10,inf=1e9;
int n,m,e[M],ne[M],w[M],h[N],idx,diff[M],d[N],sum;
bool allow[LENGTH][AB];
int fix[LENGTH],LLimit[AB],RLimit[AB];
int super_s=0;
int super_t=1e3+9;
int real_s=1e3+8;
int real_t=1e3+7;
int alpha_bet=1;
int position=27;
queue<int>q;
struct node{
   int ch,pos,id;
};
vector<node>E;
void add(int a,int b,int c){
   e[idx]=b;w[idx]=c;ne[idx]=h[a],h[a]=idx++;
   e[idx]=a;w[idx]=0;ne[idx]=h[b],h[b]=idx++;
}
bool bfs(){
   while(q.size())q.pop();
   memset(d,0,sizeof d);
   d[super_s]=1;q.push(super_s);
   while(q.size()){
      int u=q.front();
      q.pop();
      for(int i=h[u];~i;i=ne[i]){
         int v=e[i];
         if(!d[v]&&w[i]){
            q.push(v);
            d[v]=d[u]+1;
            if(v==super_t)return 1;
         }
      }
   }
   return 0;
}
int dinic(int u,int flow){
   if(u==super_t)return flow;
   int rest=flow,k;
   for(int i=h[u];(~i)&&rest;i=ne[i]){
      int v=e[i];
      if(w[i]&&d[v]==d[u]+1){
         k=dinic(v,min(rest,w[i]));
         if(!k)d[v]=0;
         w[i]-=k;
         w[i^1]+=k;
         rest-=k;
      }
   }
   return flow-rest;
}
int main(){
   cin.tie(0)->ios::sync_with_stdio(0);
   memset(h,-1,sizeof h);
   memset(fix,-1,sizeof fix);
   memset(allow,1,sizeof allow);
   int G,L;
   cin>>G>>L;
   G--;
   for(int c=0;c<AB;c++)RLimit[c]=L;
   for(int i=1;i<=G;i++){
      string s1,s2;
      cin>>s1>>s2;s1=' '+s1;s2=' '+s2;
      int Gcnt[AB]={0},Ycnt[AB]={0},Bcnt[AB]={0};
      for(int j=1;j<=L;j++){
         int c=s1[j]-'a';
         if(s2[j]=='G'){
            Gcnt[c]++;
            if(fix[j]==-1)fix[j]=c;
         }
         else if(s2[j]=='Y'){
            Ycnt[c]++;
            allow[j][c]=0;
         }
         else{
            Bcnt[c]++;
            allow[j][c]=0;
         }
      }
      for(int j=0;j<26;j++){
         int require=Ycnt[j]+Gcnt[j];
         LLimit[j]=max(LLimit[j],require);
         if(Bcnt[j]>0){
            RLimit[j]=min(RLimit[j],require);
         }
      }
   }
   for(int i=1;i<=L;i++){
      if(fix[i]!=-1){
         for(int j=0;j<26;j++){
            if(fix[i]!=j)allow[i][j]=0;
         }
      }
   }
   /*
   super_s 0
   super_t 1e3+9
   real_s 1e3+8
   real_t 1e3+7
   alpha_bet 1~26
   position 27~27+l-1
   */
   for(int c=0;c<AB;c++){
      add(real_s,c+alpha_bet,RLimit[c]-LLimit[c]);
      diff[real_s]-=LLimit[c];
      diff[c+alpha_bet]+=LLimit[c];
   }
   for(int i=1;i<=L;i++){
      for(int c=0;c<AB;c++){
         if(allow[i][c]){
            E.push_back({c,i,idx});
            add(c+alpha_bet,position+i,1);
         }
      }
   }
   for(int i=1;i<=L;i++){
      diff[i+position]--;
      diff[real_t]++;
   }
   add(real_t,real_s,inf);
   for(int i=0;i<=super_t;i++){
      if(diff[i]>0){
         add(super_s,i,diff[i]);
         sum+=diff[i];
      }
      else if(diff[i]<0){
         add(i,super_t,-diff[i]);
      }
   }
   while(bfs())while(dinic(super_s,inf));
   string ans(L,' ');
   for(int i=0;i<E.size();i++){
      int id=E[i].id,pos=E[i].pos,ch=E[i].ch;
      if(w[id]==0){
         ans[pos-1]=char('a'+ch);
      }
   }
   cout<<ans;
}
```
