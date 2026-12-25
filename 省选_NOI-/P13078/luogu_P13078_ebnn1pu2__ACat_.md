# 题目大意
给定一个包含 $N$ 个节点和 $E$ 条边的无向连通图，需要构造一个长度为 $E$ 的排列 $W = (W_1, W_2, \dots, W_E)$，其中 $W_i$ 表示第 $i$ 条道路的养护成本。

要求找出字典序最小的排列 $W$，使得该图的最小生成树恰好为给定的树 $R$。

# 解题思路
## 初步分析
观察样例一，图中的边权对应边的编号，红色边构成了要求的最小生成树。

![](https://cdn.luogu.com.cn/upload/image_hosting/8bb3wghg.png?x-oss-process=image/resize,m_lfit,h_1000,w_1000)

为了得到字典序最小的排列，我们考虑按照边编号从小到大的顺序为每条边分配养护成本 $W_i$。

以第一条边 $(3,4)$ 为例，为了确保红色边构成最小生成树，连接节点 $3$ 和 $4$ 的最小生成树路径上的最大边权必须小于边 $(3,4)$ 的权值。我们可以采用这样的策略：首先为该路径上的所有树边按编号分配较小的权值，于是 $W_4$ 和 $W_5$ 分别被赋值为 $1$ 和 $2$。接着将当前可用的最小值 $3$ 分配给 $W_1$。

接下来考虑第二条边 $(1,2)$，这是一条树边。对于树边的处理需要分为两种情况：
* 如果在处理非树边时该边已被赋值，则保持原值不变。
* 如果尚未被赋值，则将该树边赋值为当前可用的最小值。

显然，边 $(1,2)$ 尚未被赋值，因此 $W_2 = 4$。

对于第三条边 $(2,3)$，处理方式与第一条边类似。虽然路径上存在已赋值的边，但我们只需关注未赋值的边：为这些边分配较小权值后，将当前可用的最小值赋给 $W_3$。

通过上述分析，我们可以得到一个时间复杂度为 $O(n^2)$ 的解法。

## 优化
分析可知，$O(n^2)$ 算法的主要瓶颈在于处理非树边时需要重复遍历已赋值的树边。为了提升效率，我们需要找到一种能够跳过已处理边的方法。

![](https://cdn.luogu.com.cn/upload/image_hosting/tlfc68tm.png?x-oss-process=image/resize,m_lfit,h_500,w_500)

以上图为例，在处理边 $(2,6)$ 时，我们可以将路径上的树边“压缩”，即将路径上的节点直接指向最近公共祖先（LCA）。压缩后的效果如下图所示：

![](https://cdn.luogu.com.cn/upload/image_hosting/820prdhj.png?x-oss-process=image/resize,m_lfit,h_500,w_500)

这样在处理后续非树边（如边 2）时，就能避免重复遍历已处理的树边。

这种路径压缩技术可以通过类似并查集的数据结构实现。由于每条边最多被处理一次，算法的时间复杂度可优化至 $O(n\alpha(n))$，其中 $\alpha(n)$ 是并查集操作的反阿克曼函数。
# 代码
```cpp
#include<bits/stdc++.h>
#define uint unsigned int
using namespace std;
const uint N=3e5+100;

uint n,m,Min,root,cnt;
struct edge{
    uint u,v;
};
struct node{
    uint v,id;  // v: 相邻节点, id: 边编号
};
edge e[N];          // 存储所有边
vector<node> a[N];  // 邻接表存储图
uint f[N];          // 父节点数组
uint eg[N];         // 记录节点到父节点的边编号
uint dep[N];        // 节点深度
uint ans[N];        // 最终答案数组
uint col[N];        // 记录边所属的"颜色组"(压缩组)
uint w[N];          // 记录每个颜色组的当前权值
bool vis[N];        // 标记边是否已被处理
bool tedge[N];      // 标记边是否为树边

// 添加边到图中
void add(uint x){
    a[e[x].u].push_back({e[x].v,x});
    a[e[x].v].push_back({e[x].u,x});
}

// DFS遍历树，建立父子关系
void dfs(uint u){
    for(node it:a[u]){
        if(it.v==f[u]) continue;  // 跳过父节点
        eg[it.v]=it.id;           // 记录节点到父节点的边
        f[it.v]=u;                // 设置父节点
        dep[it.v]=dep[u]+1;       // 计算深度
        dfs(it.v);                // 递归遍历
    }
}

// 获取边的子节点(深度较大的端点)
uint son(uint x){
    if(dep[e[x].u]>dep[e[x].v]) return e[x].u;
    return e[x].v;
}

// 处理非树边，进行路径压缩
void solve(uint x,uint y){
    vector<uint> E;  // 存储路径上的节点
    
    // 寻找x和y的路径
    while(x!=y){
        if(dep[x]>=dep[y]){
            E.push_back(x);
            x=f[x];
        }else{
            E.push_back(y);
            y=f[y];
        }
    }
    
    // 创建新的颜色组
    ++cnt;
    w[cnt]=Min;  // 记录该组的起始权值
    
    // 处理路径上的所有节点
    for(uint it:E){
        f[it]=x;  // 路径压缩：将所有节点直接指向LCA
        
        if(!eg[it]) continue;  // 如果没有到父节点的边，跳过
        
        col[eg[it]]=cnt;       // 记录边所属的颜色组
        vis[eg[it]]=true;      // 标记边已处理
        eg[it]=0;              // 清空边记录
        Min++;                 // 增加可用权值计数器
    }
}

// 快读函数
uint rd(){
    char c=getchar();uint res=0;
    while(c<'0'||c>'9')
        c=getchar();
    while(c>='0'&&c<='9'){
        res=res*10+c-'0';
        c=getchar();
    }
    return res;
}

// 快写函数
void wt(uint x){
    if(x<0) putchar('-'),x=-x;
    if(x<10) putchar(x+'0');
    else wt(x/10),putchar(x%10+'0');
}

int main(){
    n=rd(),m=rd();
    
    // 读入所有边
    for(int i=1;i<=m;i++)
        e[i]={rd(),rd()};
    
    // 构建最小生成树
    for(int i=1;i<n;i++){
        int x=rd();
        add(x);              // 添加边到图中
        tedge[x]=true;       // 标记为树边
        root=e[x].u;         // 记录根节点(任意树边的一个端点)
    }
    
    // 从根节点开始DFS建立树结构
    dfs(root);
    
    Min=0;  // 初始化可用权值计数器
    
    // 处理所有边
    for(int i=1;i<=m;i++){
        if(tedge[i]){  // 如果是树边
            if(vis[i]) continue;      // 如果已被处理，跳过
            ans[i]=++Min;             // 分配当前最小权值
            eg[son(i)]=0;             // 清空子节点的边记录
            vis[i]=true;              // 标记为已处理
        }else{  // 如果是非树边
            solve(e[i].u,e[i].v);     // 处理路径压缩
            ans[i]=++Min;             // 为非树边分配权值
        }
    }
    
    // 输出最终结果
    for(int i=1;i<=m;i++){
        if(col[i]){  // 如果边属于某个颜色组
            w[col[i]]++;              // 增加该组的当前权值
            wt(w[col[i]]);            // 输出该权值
        }else wt(ans[i]);             // 否则输出预先分配的权值
        putchar(' ');
    }
    
    return 0;
}
```
代码经 AI 注释，但其他都是我自己写的。
