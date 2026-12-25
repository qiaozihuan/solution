考虑使用点随机化做法。

首先先随机 $6$ 个点，那么对于一个点到其他 $5$ 个点的出边而言，其中必定有 $3$ 条边要么全部是存在要么全部是不存在，对于这三条状态相同的边而言，其之间的边假若状态与一个点到这三个点的边状态相同则有一个三条边状态都相同的三角形，否则这三个点两两之间的边构成一个三条边状态相同的三角形，也就是我们总可以找到一个三角形使得其三条边状态相同，随后我们考虑其他点与这个三角形的三个点去询问，先对两条边各问一次，不难发现其中假若有一次满足这个点到某条边的两个端点的边均存在或者均不存在就可以直接确定这个点到三角形三个顶点的边是否存在，否则就要再询问一次，然后确定了每个点到三角形的顶点的边是否存在后，就可以花费一次询问问出任意边 $(u,v)$ 是否存在，具体流程为询问 $(u,v,x)$ 其中 $x$ 是三角形一个顶点，由于知道了 $(u,x),(v,x)$ 的信息所以根据回答可以推出 $(u,v)$ 是否存在。

然后考虑对剩下的点集增量构造，每次处理一个新的点 $u$ 连向原来的点集 $S$ 中的所有点的边是否存在，首先把 $S$ 中的点两两分组，对于每一组点 $(x,y)$ 我们询问 $(u,x,y)$，由于已经知道了 $(x,y)$ 的信息，所以假若 $(u,x),(u,y)$ 均存在或者均不存在就可以直接确定，否则我们知道两条边状态不同，就将一条边去递归，求出递归的边的答案后再去确定另一条边的状态，递归边界是只有一条边，对于边界按照上面所说的花费一次询问回答一条边的方法即可。

注意到假若点集 $S$ 到点 $u$ 的边中存在的边占比是 $\frac{1}{a}$，那么只需要一次询问就可以回答的概率是 $\frac{1}{a^2} + (1 - \frac{1}{a})^2$，通过一些数学知识可以知道无论 $a$ 是多少，这个概率至少有一半，也就是期望意义下询问次数所占总边数的比例是 $f(1)$，其中 $f(x)$ 表示询问比例为 $x$ 的边需要的询问次数占总边数的比例，有 $f(x) = \frac{x}{2} + f(\frac{x}{4})$，我们可以求得 $f(x) = \frac{2}{3} \times x$，也就是大概需要总边数的 $\frac{2}{3}$ 次询问，可以通过官方数据。


```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 100;
int E[N+114][N+114];
int del[N+14][N+14];
int vis[N+14][N+14];
int A,B,C;
#define id(u,v) ((u-1)*N+v-1)
mt19937 rd(time(0));
vector<int> to[N*N+N+114514];
int ask(int a,int b,int c){
    if(a==b) assert(0);
    int ans;
    if(vis[a][b]==1&&vis[a][c]==1&&vis[b][c]==1){
        ans=E[a][b]+E[a][c]+E[b][c];
    }else{
        cout<<"?"<<' '<<a<<' '<<b<<' '<<c<<endl;
        cin>>ans;
    }
    return ans-del[a][b]*E[a][b]-del[b][c]*E[b][c]-del[a][c]*E[a][c];
}
void expand(int now){
    for(int v:to[now]){
        E[v%N+1][v/N+1]=E[v/N+1][v%N+1]=E[now/N+1][now%N+1]^1;
        vis[v%N+1][v/N+1]=vis[v/N+1][v%N+1]=1;
        expand(v);
    }
    to[now].clear();
}
void solve(int u,vector<int> P){
    if(P.size()==0) return ;
    if(P.size()==1){
        E[u][P[0]]=E[P[0]][u]=ask(A,u,P[0]);
        vis[u][P[0]]=vis[P[0]][u]=1;
        expand(id(u,P[0]));
        return ;
    }
    shuffle(P.begin(),P.end(),rd);
    vector<int> Q;
    if(P.size()%2==1) Q.push_back(P.back()),P.pop_back();
    for(int i=0;i<P.size();i+=2){
        int c=ask(u,P[i],P[i+1]);
        if(c==2){
            E[u][P[i]]=E[P[i]][u]=E[u][P[i+1]]=E[P[i+1]][u]=1;
            expand(id(u,P[i]));
            expand(id(u,P[i+1]));
        }else if(c==0){
            E[u][P[i]]=E[P[i]][u]=E[u][P[i+1]]=E[P[i+1]][u]=0;
            expand(id(u,P[i]));
            expand(id(u,P[i+1]));
        }else{
            to[id(u,P[i])].push_back(id(u,P[i+1]));
            Q.push_back(P[i]);
        }
    }
    solve(u,Q);
}
int flag;
vector<int> s;
void dfs(int h,int lst){
    if(h>3){
        cout<<"?"<<' '<<A<<' '<<B<<' '<<C<<endl;
        int ans;
        cin>>ans;
        if(ans==0){
            flag=1;
        }else if(ans==3){
            flag=2;
        }
        return ;
    }
    for(int i=lst+1;i<=6;i++){
        if(h==1){
            A=s[i-1];
            dfs(h+1,i);
            if(flag!=0) return ;
            A=0;
        }else if(h==2){
            B=s[i-1];
            dfs(h+1,i);
            if(flag!=0) return ;
            B=0;
        }else{
            C=s[i-1];
            dfs(h+1,i);
            if(flag!=0) return ;
            C=0;
        }
    }
}
vector<int> op;
int main(){
    set<int> S;
    while(S.size()<6){
        S.insert(rd()%N+1);
    }
    for(int x:S) s.push_back(x);
    dfs(1,0);
    if(rd()%2) swap(A,B);
    if(rd()%2) swap(B,C);
    if(flag==2) E[A][B]=E[B][A]=E[A][C]=E[C][A]=E[B][C]=E[C][B]=1;
    else E[A][B]=E[B][A]=E[A][C]=E[C][A]=E[B][C]=E[C][B]=0;
    vis[A][B]=vis[B][A]=vis[A][C]=vis[C][A]=vis[B][C]=vis[C][B]=1;
    del[A][B]=del[B][A]=1;
    del[A][C]=del[C][A]=1;
    for(int i=1;i<=N;i++) op.push_back(i);
    shuffle(op.begin(),op.end(),rd);
    for(int i:op){
        if(i!=A&&i!=B&&i!=C){
            if(rd()%2) swap(B,C);
            int f=B;
            int c=ask(A,f,i);
            if(c==2){
                E[i][A]=E[A][i]=E[i][f]=E[f][i]=1;
                int b=ask(A,C,i);
                E[i][C]=E[C][i]=b-E[A][i];
            }else if(c==0){
                E[i][A]=E[A][i]=E[i][f]=E[f][i]=0;
                int b=ask(A,C,i);
                E[i][C]=E[C][i]=b-E[A][i];
            }else{
                int g=C;
                int b=ask(A,g,i);
                if(b==2){
                    E[i][A]=E[A][i]=E[i][g]=E[g][i]=1;
                    E[i][f]=E[f][i]=0;

                }else if(b==0){
                    E[i][A]=E[A][i]=E[i][g]=E[g][i]=0;
                    E[i][f]=E[f][i]=1;
                }else{
                    int a=ask(f,g,i)-E[f][g];
                    E[i][A]=E[A][i]=(a+b+c)/2-a;
                    E[i][f]=E[f][i]=(a+b+c)/2-b;
                    E[i][g]=E[g][i]=(a+b+c)/2-c;
                }
            }
            del[i][A]=del[A][i]=1;
            vis[i][A]=vis[A][i]=vis[i][B]=vis[B][i]=vis[i][C]=vis[C][i]=1;
        }
    }
    vector<int> P;
    for(int i=1;i<=N;i++){
        if(i!=A&&i!=B&&i!=C){
            solve(i,P);
            for(int x:P) vis[i][x]=vis[x][i]=true,del[i][x]=del[x][i]=true;
            P.push_back(i);
        }
    }
    cout<<"!"<<endl;
    for(int i=1;i<=N;i++){
        for(int j=1;j<=N;j++) cout<<E[i][j];
        cout<<endl;
    }
    return 0;
}
```
