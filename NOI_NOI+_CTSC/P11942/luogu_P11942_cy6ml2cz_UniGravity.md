发现打乱操作不会影响题目中的这个性质。

考虑建图。考虑将行和列都看成点，行编号为 $[0,n)$，列编号 $[n,2n)$。考虑若 $a_{i,j}=1$ 则连一条 $i\to j+n$ 的边，否则连 $j+n\to i$。

考虑研究图的结构。首先这个图一定是二分图。然后发现题目的限制相当于不存在四元环。然后发现对于六元环，连接相对的两个点的边（显然这个边一定存在）无论朝向哪个方向都会使得某一边出现四元环。然后发现八元环可以拆成六元环加四元环，因此图也不存在八元环。

以此类推发现图不存在偶环。由于图为二分图因此不存在奇环。因此图为 DAG。同时每个点都向 DAG 上层数更大的二分图另一端点连边。

![](https://cdn.luogu.com.cn/upload/image_hosting/nxeu2yj5.png)

因此只要我们知道每个点在 DAG 的哪一层就可以推出所有连出的边，进而推出整个数组，一共只有 $O(n)$ 个点，因此我们成功将数据压缩到了 $O(n)$ 大小。

考虑选择某些特定的边以确定整个 DAG。发现我们可以找出这个 DAG 的一个生成树，这样连边：

![](https://cdn.luogu.com.cn/upload/image_hosting/scche2m3.png)

此时新图跑拓扑排序后所有点的深度是唯一确定的。于是做完了，需要传递的边数为 $2n-1$。

```cpp
const int N=1005;
int n,ine[N],dep[N];
vector<int>e[N];
void send(vector<vector<int>>A){
    cerr<<"send\n";
    n=A.size();
    forto(i,0,n*2)e[i].clear(),ine[i]=dep[i]=0;
    forv(i,n)forv(j,n){
        if(A[i][j])e[i].eb(j+n),ine[j+n]++;
        else e[j+n].eb(i),ine[i]++;
    }
    queue<int>q;
    forv(i,n*2)if(!ine[i])dep[i]=1,q.push(i);
    while(!q.empty()){
        int x=q.front();q.pop();
        for(int y:e[x]){
            dep[y]=max(dep[y],dep[x]+1),ine[y]--;
            if(!ine[y])q.push(y);
        }
    }
    // forv(i,n*2)cerr<<i<<": "<<dep[i]<<'\n';
    int mx=0;forv(i,n*2)mx=max(mx,dep[i]);
    forto(d,1,mx-1){
        int p=-1;
        forv(i,n*2)if(dep[i]==d){p=i;break;}
        forv(i,n*2)if(dep[i]==d+1){
            if(i<n)select(i,p-n);//,cerr<<i<<' '<<p-n<<'\n';
            else select(p,i-n);//,cerr<<p<<' '<<i-n<<'\n';
        }
    }
}

vector<vector<int>>reconstruct(vector<vector<int>>B){
    cerr<<"reconstruct\n";
    vector<vector<int>>A=B;
    n=B.size();
    forto(i,0,n*2)e[i].clear(),ine[i]=dep[i]=0;
    forv(i,n)forv(j,n)if(B[i][j]!=-1){
        if(B[i][j])e[i].eb(j+n),ine[j+n]++;
        else e[j+n].eb(i),ine[i]++;
    }
    queue<int>q;
    forv(i,n*2)if(!ine[i])dep[i]=1,q.push(i);
    while(!q.empty()){
        int x=q.front();q.pop();
        for(int y:e[x]){
            dep[y]=max(dep[y],dep[x]+1),ine[y]--;
            if(!ine[y])q.push(y);
        }
    }
    int mx=0;forv(i,n*2)mx=max(mx,dep[i]);
    vector<int>v0,v1;
    forto(d,1,mx){
        forv(i,n*2)if(dep[i]==d){
            if(i<n){
                v0.eb(i);
                forv(j,n)A[i][j]=1;
                for(int j:v1)A[i][j]=0;
            }else{
                v1.eb(i-n);
                forv(j,n)A[j][i-n]=0;
                for(int j:v0)A[j][i-n]=1;
            }
        }
    }
    return A;
}
```
