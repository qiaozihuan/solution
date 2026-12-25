## 1

我们先研究满足条件的排列长啥样。

::::success[一种有用的转化]

**Dilworth's theorem**：最小链划分等于最长反链。

因此合法的排列一定可以被划分成不多于两个链。

::::

## 2

对什么计数呢？

::::info[初步想法]

我们想要枚举其中一条链，然后计数所有剩下是位置也是链的排列。不过会算重。

::::

怎么才能不重呢？

::::success[成熟想法]

对于原排列 $P$，先选择 $P_0$ 作为 **上链** 的第一个元素，然后每次找到**后面第一个**比它大的数，作为上链的下一个元素。如果剩下的元素组成的序列也是升序的链，则合法，叫做 **下链**。

这就是“排列最长反链为 2”的充要条件。证明是容易的，考虑调整法。

如果要计数的话，枚举上链。空出来的位置就是下链的，直接从小到大填。最后检查一下是否满足“每次找到第一个比它大的数”的条件。

::::

## 3

找规律。

::::info[形式化一点]

刚才说要检查“每次找到第一个比它大的数”，实际上就是要检查两者之间没有更大的元素。

假如上链中相邻两个元素是 $(i, P_i), (j, P_j)$，那么对于 $i < k < j$，必须要有 $P_k < P_i$。

假如到第 $i$ 个位置，目前的上链的末尾是 $last$，则这之前的所有 $i$ 个元素都 $\le P_{last}$，因此我们发现一个上述条件的等价转化：不论到第几个位置，都有 $P_{last} \ge i$。

::::

::::info[打表]

写如下打表程序，其中包括了：验证刚才转化等价的猜想、输出所有位置 $P_{last}$ 形态。

```
int n;
int p[15];

int main(){
    cin >> n;
    for (int i = 0; i < n; i++) p[i] = i;

    int cnt = 0;
    do{
        vector <int> up, down;
        int cur = -1;
        bool guess = 1;
        for (int i = 0; i < n; i++){
            if (p[i] > cur){
                up.push_back(p[i]);
                cur = p[i];
            } else {
                down.push_back(p[i]);
            }
        }
        bool ok = 1;
        for (int i = 0; i < len(down) - 1; i++){
            if (down[i] > down[i + 1]){
                ok = 0;
                break;
            }
        }
        if (ok){
            vector <int> t(p, p + n);
            for (int i = 1; i < n; i++) t[i] = max(t[i], t[i - 1]); // t[i] 就是 $P_{last_i}$
            for (int i = 0; i < n; i++) assert(t[i] - i >= 0); // 验证猜想的必要性
            for (int i = n - 1; i >= 0; i--){ // 直观输出
                for (int j = 0; j < n; j++) cerr << (t[j] == i? "--": "  ");
                cerr << endl;
            }
            cnt++;
        }
    } while (next_permutation(p, p + n));
    
    return 0;
}
```

::::

::::::::success[联想]

::::info[表中一段]
```
          ------
        --      
                
                
      --        
    --          
  --            
--              
        --------
                
                
                
      --        
    --          
  --            
--              
              --
            --  
          --    
      ----      
                
    --          
  --            
--              
            ----
                
          --    
      ----      
                
    --          
  --            
--              
              --
          ----  
                
      ----      
                
    --          
  --            
--              
            ----
          --    
                
      ----      
                
    --          
  --            
--              
```
::::

发现这个轮廓很像格路计数，从 $(0, 0)$ 出发，每一步向右或者向上走，到达 $(n - 1, n - 1)$，但是不能触碰到直线 $y = x - 1$。

如果输出总方案数的话，也会发现方案数正是卡特兰数。

::::::::

## 4

回归原问题。

到这里我们已经完全搞明白了要计数什么，以及有了很容易计数的转化。

::::info[接近正解]

对于一次询问，我们确定了序列的一个前缀。相当于已经确定了上下链的一部分。因此，只要合法，就是上面的格路计数换一个起点。

合法需要满足什么条件呢？

1. 下链升序；
2. 下链没有超出上链（这个其实不需要维护，因为一旦违反，这个元素会被算作上链）；
3. 下链的元素是从小到大填的。

因此暴力寻找上链，暴力检查下链是否满足上面的限制，如果合法就格路计数。可以有 $O(qn)$ 做法，获得 37 分。

::::

## 5

使用简单的 ds 工具结束比赛！

::::::success[最终做法]

::::info[一个 ds]

显然这个可以用倍增优化。上链是从第一个元素出发，一个一个跳 next 跳出来的。因此预处理出每个元素后第一个比它大的元素位置，以及这一段对应的下链的合法性、开头结尾元素。可以在 $O(q \log n)$ 内找到格路计数的起点、检查 **条件 1**。

::::
::::info[两个 ds]

发现检查 **条件 3** 相当于，记下链的末尾为 $x$，则查询序列中 $\le x$ 的值是否都存在。

这样有非常多的实现方法。我在实战中选择离线下来，沿 $x$ 扫描，查询线段树上 $[l, r]$ 已加入元素个数是否恰好为 $x$。

当然也可以用 BIT 实现，或者直接拍一个主席树在线查询。随你怎么写。

> 你说的对，但是感觉不如 **zkw 线段树**。zkw 线段树是线段树中一个非常好用的写法。保留原有线段树的儿子父亲结构，忽略一些没有实际意义的合并，直接压缩在 $[1, 2n)$ 的下标中存储。可以使用**两行**实现初始化，**两行**实现修改，**四行**实现查询。我现在每天用 zkw 线段树都能写 $10^9$ 个简单操作的线段树，也就是现实生活中 $10^{14}$ 次区间修改查询操作，这便是 zkw 线段树给我的骄傲的资本。

::::

于是做完了，时间复杂度 $O((n + q) \log n)$。
::::::

## 6

::::::success[代码]
::::error[代码你都贺]
```
/* 哈哈我把板子藏起来了，这下贺不了了吧 */

int n;
int p[300005];

int inc[300005];
int nxt[20][300005];
bool invalid[20][300005];
int mn[20][300005], mx[20][300005];

int q;

int x[300005], y[300005];

bool ok[300005];
int pos[300005];
int sgt[600005];
vector <tuple <int, int, int>> bkt[300005];

Z fact[600005] = {1}, finv[600005];
inline Z M(int x, int y){
    if (x < 0 or y < 0) return Z(0);
    return fact[x + y] * finv[x] * finv[y];
}

int main(){
    for (int i = 1; i <= 600000; i++) fact[i] = fact[i - 1] * i;
    finv[600000] = fact[600000].inv();
    for (int i = 600000; i >= 1; i--) finv[i - 1] = finv[i] * i;

    cin >> n;
    for (int i = 0; i < n; i++) cin >> p[i], p[i]--;

    // 预处理向右的连续上升段
    inc[n] = inc[n - 1] = n;
    for (int i = n - 2; i >= 0; i--) inc[i] = (p[i] > p[i + 1]? i: inc[i + 1]);

    // 预处理 next
    nxt[0][n] = n;
    invalid[0][n] = 1;
    mn[0][n] = -1e9;
    mx[0][n] = 1e9;
    stack <int> st;
    for (int i = n - 1; i >= 0; i--){
        while (!st.empty() and p[st.top()] < p[i]) st.pop();
        int j = (st.empty()? n: st.top());
        nxt[0][i] = j;
        invalid[0][i] = (j > inc[i + 1]); // 检查段内部是否升序
        if (j == i + 1) mn[0][i] = 1e9, mx[0][i] = -1e9; // 特判为空的情况
        else mn[0][i] = p[i + 1], mx[0][i] = p[j - 1];
        st.push(i);
    }

    for (int i = 0; i < 19; i++){
        for (int j = 0; j <= n; j++){
            int k = nxt[i][j];
            nxt[i + 1][j] = nxt[i][k];
            invalid[i + 1][j] = (invalid[i][j] or invalid[i][k] or mx[i][j] > mn[i][k]); // 检查段之间能否拼接
            mn[i + 1][j] = (mn[i][j] == 1e9? mn[i][k]: mn[i][j]);
            mx[i + 1][j] = (mx[i][k] == -1e9? mx[i][j]: mx[i][k]);
        }
    }

    cin >> q;
    for (int i = 0; i < q; i++){
        int l, r; cin >> l >> r;
        l--, r--;
        int cur = l; // 上链的末尾坐标
        ok[i] = 1;
        int low = -1; // 下链的末尾值
        for (int j = 19; j >= 0; j--){ // 倍增跳，检查条件 1
            if (nxt[j][cur] > r) continue;
            if (invalid[j][cur] or mn[j][cur] < low){
                ok[i] = 0;
                break;
            }
            low = (mx[j][cur] == -1e9? low: mx[j][cur]);
            cur = nxt[j][cur];
        }
        if (cur < r){
            if (r > inc[cur + 1] or p[cur + 1] < low){
                ok[i] = 0;
            } else {
                low = p[r];
            }
        }
        if (ok[i] and low >= 0){
            bkt[low].push_back({i, l, r});
        }
        // 计算格路计数的起点
        x[i] = n - r + l - 2;
        y[i] = n - p[cur] - 1;
    }

    for (int i = 0; i < n; i++) pos[p[i]] = i;
    for (int i = 0; i < n; i++){ // 检查条件 3
        for (int p = pos[i] + n; p; p >>= 1) sgt[p] += 1; // 单点加一
        for (auto [qid, l, r]: bkt[i]){
            int sum = 0;
            for (l += n, r += n + 1; l < r; l >>= 1, r >>= 1){ // 区间求和
                if (l & 1) sum += sgt[l++];
                if (r & 1) sum += sgt[--r];
            }
            if (sum <= i) ok[qid] = 0; // 检查条件 3
        }
    }

    for (int i = 0; i < q; i++){
        if (!ok[i]) cout << 0 << endl;
        else if (x[i] == -1) cout << 1 << endl; // 特判一下全部都确定的情况
        // 直接反射容斥，不会的去学习卡特兰数推导
        else cout << M(x[i], y[i]) - M(x[i] + 2, y[i] - 2) << endl;
    }
    
    return 0;
}
```
::::
::::::
