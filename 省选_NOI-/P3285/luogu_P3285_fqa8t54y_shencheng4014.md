# P3285 [SCOI2014] 方伯伯的OJ

感觉题解区的动态开点线段树的方法不多，我来补一篇。

## 思路:

主要是观察到他进行的操作一直都是对于中间的点删除，两边的点删除或者增加，而且有查询第 $k$ 大的数的相关操作，值域又是 $10^8$，自然想到动态开点线段树（~~其实是因为不会写平衡树~~），又考虑两边的点，中间的点操作相对独立，也就是说大多数操作都是可以分区域进行的，那么就可以对于左，中，右三块分别建立一个动态开点权值线段树，在这里面，为了实现操作，权值是用于确定排名，真实编号的确定则可以使用哈希。

其实大概思路就是控制中间的那棵树的每个节点用于存储删除的点的个数，而左右两边每个节点则用于存储存在的点的个数，再用哈希来处理编号的变化就可以了。

还有就是，因为要查询排名对应的编号，那么就要对于左右两边的节点单独开两个数组存储权值对应的编号。

下面是对于每个操作的详细实现流程：

操作 $1$：直接改变对应编号的哈希值，建立相关映射，具体实现可以看代码。

操作 $2$、$3$：首先判断对应编号所在的区域（为了快速判断，可以直接用哈希把这玩意存下来，因为这里的每一个操作之后，你是可以知道每一个编号所在的区域的），然后这个区域如果是中间，对应节点 $+1$ ，两边就 $-1$，然后再把要移动到的那棵线段树上面的对应节点 $+1$ 就可以了。

操作 $4$：这个需要存储每个区域的数（存在或者缺失）的数量，快速判断查询的数所在区域。然后在对应线段树上二分即可。要注意的就是中间的线段树和两边的线段树操作不太一样，建议写两个函数。

## 注：

首先就是权值的处理。可以直接给两个变量 $L$，$R$，然后如果放在左边，那么这玩意的权值就可以赋为 $L$，这样他就是左边第一个，排名为 $1$，当然就是所有数里面排名为 $1$，然后 $L+1$，为下一个挪过来的数做准备，右边的 $R$ 类似，只不过初值赋为 $1$，然后操作完了 $R+1$ 就可以了。也因此，左右两边的值域就是 $[1,m]$，和中间的值域不太相同，这是需要注意的。

还有就是对于空节点的处理，空节点可以直接不用管，因为一般写法都是默认空节点指向 $0$，只要不乱搞节点 $0$ 的数据，对答案是造不成影响的。

然后就是对于复杂的编号映射关系的处理，其实只用抓住关键：你让每一个点都用一个真实编号，然后不管怎么换编号，只需要让新编号指向真实编号，就不会出现索引混乱的问题，而对应的线段树从属问题，编号对应的权值的问题，都可以用当前编号映射到真实编号，再用真实编号映射其它值的方式来解决。如果觉得写的时候感觉自己的索引混乱，建议先停一下，仔细理清楚思路，搞明白每一个映射的作用，再来写。其实如果写的时候加注释可能会更好写。



## code：

~~~cpp
#include <bits/stdc++.h>
using namespace std;
const int N=1e5+100; // 常量定义，用于数组大小

// 使用哈希表维护各种映射关系
unordered_map <int,int> idx;  // 用户输入编号 -> 真实编号的映射
unordered_map <int,int> val;  // 真实编号 -> 权值的映射 
unordered_map <int,int> bel;  // 真实编号 -> 所属区域的映射 (0:中间,1:第一部分,2:第三部分)
unordered_map <int,int> pre;  // 真实编号 -> 显示给用户的编号 (用于操作1修改)

// 全局变量定义
int rt[3], sum[3];  // 三个线段树的根节点和三个区域的用户数量
int L, R;           // 第一部分和第三部分的权值分配边界
int ltr[N], rtr[N]; // 权值到真实编号的映射（第一部分和第三部分）

// 动态开点线段树节点结构
struct node {
    int cnt, ls, rs;  // 节点计数，左右子节点
} tr[N<<7];           // 线段树数组，开大空间
int tot;               // 线段树节点计数器

// 更新线段树：在位置pos上增加k
void update(int &p, int l, int r, int pos, int k) {
    if(!p) p = ++tot;     // 动态开点
    tr[p].cnt += k;       // 更新节点计数
    if(l == r) return;    // 到达叶子节点
    int mid = (l + r) >> 1;
    if(pos <= mid) update(tr[p].ls, l, mid, pos, k);  // 更新左子树
    else update(tr[p].rs, mid+1, r, pos, k);          // 更新右子树
}

// 查询线段树：权值小于k的数量
int query(int &p, int l, int r, int k) {
    if(!p) p = ++tot;     // 动态开点
    if(l == r) return 0;  // 叶子节点返回0
    int mid = (l + r) >> 1;
    if(k <= mid) return query(tr[p].ls, l, mid, k);  // 只在左子树查询
    else return tr[tr[p].ls].cnt + query(tr[p].rs, mid+1, r, k);  // 左子树全加，递归右子树
}

// 查询线段树：第rk个未被删除的元素（用于中间部分）
int query2(int &p, int l, int r, int rk) {
    if(!p) p = ++tot;
    if(l == r) return l;  // 叶子节点直接返回位置
    int mid = (l + r) >> 1;
    int cntl = mid - l + 1 - tr[tr[p].ls].cnt;  // 左区间未被删除的元素数
    if(rk <= cntl) return query2(tr[p].ls, l, mid, rk);  // 在左区间
    else return query2(tr[p].rs, mid+1, r, rk - cntl);  // 在右区间
}

// 查询线段树：第rk小的元素（用于第一部分和第三部分）
int query3(int &p, int l, int r, int rk) {
    if(l == r) return l;  // 叶子节点直接返回位置
    int mid = (l + r) >> 1;
    if(rk <= tr[tr[p].ls].cnt) return query3(tr[p].ls, l, mid, rk);  // 在左子树
    else return query3(tr[p].rs, mid+1, r, rk - tr[tr[p].ls].cnt);  // 在右子树
}

int n, m;  // 初始用户数和操作数

// 查询用户x的当前排名
int queryrk(int x) {
    int rx = idx[x];  // 获取真实编号
    int in = bel[rx]; // 获取所在区域
    int vl = val[rx]; // 获取权值
    
    // 如果用户不存在，初始化
    if(!rx) {
        rx = idx[x] = x;  // 真实编号
        vl = val[rx] = x; // 初始权值
    }
    
    // 根据所在区域计算排名
    if(in == 0) {  // 中间部分
        int suml = sum[1];  // 第一部分用户数
        // 排名 = 第一部分用户数 + (当前编号 - 前面被删除的用户数)
        suml += rx - query(rt[0], 1, n, vl);
        return suml;
    } 
    if(in == 1) {  // 第一部分
        // 排名 = 第一部分中权值大于等于当前权值的用户数
        return query(rt[1], 1, m, vl) + 1;
    }
    if(in == 2) {  // 第三部分
        // 排名 = 前两部分用户数 + 第三部分中权值小于当前权值的用户数 + 1
        return sum[0] + sum[1] + query(rt[2], 1, m, vl) + 1;
    }
    return 0;  // 避免警告
}

// 将用户x提升到第一位
int getfront(int x) {
    int rk = queryrk(x);  // 查询原排名
    int rx = idx[x];      // 真实编号
    int in = bel[rx];     // 原区域
    int vl = val[rx];     // 原权值
    
    // 从原区域删除用户
    sum[in]--;
    if(in == 0) 
        update(rt[0], 1, n, vl, 1);   // 中间部分：标记删除
    else 
        update(rt[in], 1, m, vl, -1); // 第一/三部分：移除权值
    
    // 加入第一部分
    sum[1]++;
    update(rt[1], 1, m, L, 1);  // 在新权值位置插入
    bel[rx] = 1;    // 更新区域
    val[rx] = L;    // 更新权值
    ltr[L] = rx;    // 记录权值对应的真实编号
    L--;             // 权值递减
    
    return rk;  // 返回原排名
}

// 将用户x降到最后一位
int getback(int x) {
    int rk = queryrk(x);  // 查询原排名
    int rx = idx[x];      // 真实编号
    int in = bel[rx];     // 原区域
    int vl = val[rx];     // 原权值
    
    // 从原区域删除用户
    sum[in]--;
    if(in == 0) 
        update(rt[0], 1, n, vl, 1);   // 中间部分：标记删除
    else 
        update(rt[in], 1, m, vl, -1); // 第一/三部分：移除权值
    
    // 加入第三部分
    sum[2]++;
    update(rt[2], 1, m, R, 1);  // 在新权值位置插入
    bel[rx] = 2;    // 更新区域
    val[rx] = R;    // 更新权值
    rtr[R] = rx;    // 记录权值对应的真实编号
    R++;            // 权值递增
    
    return rk;  // 返回原排名
}

// 修改用户x的编号为y
int changeid(int x, int y) {
    int rk = queryrk(x);  // 查询当前排名
    idx[y] = idx[x];      // 新编号映射到原真实编号
    pre[idx[y]] = y;      // 更新真实编号对应的显示编号
    return rk;            // 返回排名
}

// 查询排名为x的用户编号
int queryid(int x) {
    int k;
    if(x <= sum[1]) {  // 第一部分
        // 查询第一部分中第x小的权值对应的真实编号
        k = ltr[query3(rt[1], 1, m, x)];
    }
    else if(x > sum[0] + sum[1]) {  // 第三部分
        // 查询第三部分中第(x-sum[0]-sum[1])小的权值对应的真实编号
        k = rtr[query3(rt[2], 1, m, x - sum[0] - sum[1])];
    }
    else {  // 中间部分
        // 查询中间部分中第(x-sum[1])个未被删除的用户
        k = query2(rt[0], 1, n, x - sum[1]);
    }
    // 返回显示编号（若未修改则返回真实编号）
    if(!pre[k]) pre[k] = k;
    return pre[k];
}

int lastans;  // 记录上一次操作的输出，用于解密
int main() {
    ios::sync_with_stdio(0);
    cin.tie(0); cout.tie(0);
    cin >> n >> m;
    sum[0] = n;  // 初始所有用户在中间部分
    L = m;       // 第一部分权值从m开始递减
    R = 1;       // 第三部分权值从1开始递增
    
    for(int i = 1; i <= m; i++) {
        int opt, x;
        cin >> opt >> x;
        x-=lastans;
        if(opt == 1) {  // 修改编号
            int y; cin >> y;
            y-=lastans;
            lastans = changeid(x, y);
        }
        if(opt == 2) lastans = getfront(x);  // 提升到第一位
        if(opt == 3) lastans = getback(x);   // 降到最后一位
        if(opt == 4) lastans = queryid(x);   // 查询排名为x的用户
        cout << lastans << '\n';  // 输出本次操作结果
    }
    return 0;
}
~~~
