### 分析
由给定的条件，我们可以得到以下结论：
+ 每个空地在水平 / 竖直方向上分别**至多**会被**一门炮**打到。
> 由于光所走过的路径反向后不变，若两门炮最后打到空地上时，激光是同一方向（同为水平或竖直），两门炮将互相攻击，不符题意。故同一方向上，只会有至多一门炮。

又由于每个空地必须被覆盖，设两门**在某一状态下**能打到空地的炮编号为 $a,b$（原本是 $a\ne b$，但 $a=b$ 也没错），设事件 $A$ 表示 $a$ 炮当前状态可打到此空地，$B$ 同理，则满足 $A\vee B$，此问题即转化为 $\texttt{2-SAT}$ 的形式。

tips：若存在空地使得不存在任意状态下的炮能打到该空地，只对其按板板直接连边是不会产生任何限制，原问题实际上是无解的，需要特判。


### 代码
```cpp
//......
/*
以下代码中，1 - pcnt 为炮塔保持不变，pcnt + 1 - 2 * pcnt 为炮塔转向。
*/
int id(int x, int y) {return (x - 1) * m + y;}
bool out(int x, int y) {return !x || !y || x > n || y > m;}
int rev(int id) {return id > pcnt? id - pcnt: id + pcnt;}
bool check(int x, int y, int d, int mode)//判断 (x,y) 的炮塔向 d 方向发射激光是否可行，mode 表是否标记
{
    bool f = false;
    int sx = x, sy = y, nd = d;
    while(!out(x, y) && s[x][y] != '#')
    {
        if(s[x][y] == '|' || s[x][y] == '-')
        {
            if(f) return false;
            f = true;
        }
        if(s[x][y] == '/')//0->3 1->2 2->1 3->0
            d = 3 - d;
        if(s[x][y] == '\\')//0->1 1->0 2->3 3->2
            d ^= 1;
        if(s[x][y] == '.' && mode) p[id(x, y)].push_back(nid[id(sx, sy)] + ((nd & 1) == (s[sx][sy] == '|')? 0: pcnt));//存下空地能被哪种状态下的哪个炮塔打到。
        x += dx[d], y += dy[d];
    }
    return true;
}
void tarjan(int k)
{
    dfn[k] = low[k] = ++cnt;
    instack[k] = true;
    st.push(k);
    for(int i : g[k])
    {
        if(!dfn[i]) tarjan(i), low[k] = min(low[k], low[i]);
        else if(instack[i]) low[k] = min(low[k], dfn[i]);
    }
    if(dfn[k] == low[k])
    {
        scc[k] = ++scccnt;
        instack[k] = false;
        while(st.top() != k)
        {
            instack[st.top()] = false;
            scc[st.top()] = scccnt;
            st.pop();
        }
        st.pop();
    }
}
int main()
{
    scanf("%d", &T);
    while(T--)
    {
        //init......
        for(int i = 1; i <= pcnt * 2; i++) dfn[i] = 0, g[i].clear();
        for(int i = 1; i <= n; i++)
        {
            for(int j = 1; j <= m; j++)
            {
                if(s[i][j] == '|' || s[i][j] == '-')
                {
                    int f = 0, t = nid[id(i, j)], row = s[i][j] == '-'? t: rev(t), col = s[i][j] == '|'? t: rev(t);
                    if(check(i, j, 0, 0) && check(i, j, 2, 0)) check(i, j, 0, 1), check(i, j, 2, 1), f++;
                    else g[row].push_back(col);//不能横放，则只能竖放
                    if(check(i, j, 1, 0) && check(i, j, 3, 0)) check(i, j, 1, 1), check(i, j, 3, 1), f += 2;
                    else g[col].push_back(row);
                    if(!f) goto impossible;//其实不用，上面的连边会让两种状态形成二元环，2-SAT 的无解就能判掉。
                }
            }
        }
        for(int i = 1; i <= n; i++)
        {
            for(int j = 1; j <= m; j++)
            {
                if(s[i][j] == '.')
                {
                    if(p[id(i, j)].empty()) goto impossible;//此即上文所提特判
                    int a = p[id(i, j)].front(), b = p[id(i, j)].back();
                    g[rev(a)].push_back(b), g[rev(b)].push_back(a);
                }
            }
        }
        for(int i = 1; i <= pcnt * 2; i++) if(!dfn[i]) tarjan(i);
        for(int i = 1; i <= pcnt; i++)
        {
            if(scc[i] > scc[rev(i)])
                s[px[i]][py[i]] = '|' + '-' - s[px[i]][py[i]];
            if(scc[i] == scc[rev(i)]) goto impossible;
        }
      	//out......
    }
    return 0;
}
```
