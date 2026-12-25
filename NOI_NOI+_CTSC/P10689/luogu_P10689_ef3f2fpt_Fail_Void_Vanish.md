平衡树维护区间操作的一道板题。

看到 `REVERSE` 操作应该要想到平衡树了。

这边用 FHQ 写，代码量比 splay 小得多。

首先你需要保证你会 FHQ 维护区间操作，如果你做过[维护数列](https://www.luogu.com.cn/problem/P2042)就更好了。

本题我们需要维护区间最小值、加法懒标记和翻转懒标记。

- `Add` 操作：分裂出区间 $[x ,y]$，然后修改和打标记即可。

- `REVERSE` 操作：分裂出区间 $[x ,y]$ 然后直接打标记。

- `INSERT`：分裂出区间 $[1 ,x]$ 和 $[x + 1 ,n]$，然后合并 $[1 ,x]$ 和 $p$（新建的节点），接着合并它们和 $[x + 1 ,n]$ 即可。

- `DELETE`：分裂出 $[1 ,x - 1]$，$[x ,x]$ 和 $[x + 1 ,n]$，然后合并 $[1 ,x]$ 和 $[x + 1 ,n]$ 即可。

- `MIN`：分裂出区间 $[x ,y]$，直接查询即可。

- `REVOLVE`：这个操作很新颖，好像没见过，但是也就套一层皮而已。容易发现就是交换区间中的两个区间，手玩直接看都能看出来。具体地，这两个区间为 $[x ,y - T]$ 和 $[y - T + 1 ,T]$，右移随便分析就能出来。注意要先让 $T\gets T \bmod (r - l + 1)$，我们尽量简化，也不让 $y - T < x$。此时特判 $T = 0$ 即可，也就是不做。然后我们分裂出一：$[1 ,x - 1]$；二：$[x ,y - T]$；三：$[y - T + 1 ,y]$；四：$[y + 1 ,n]$，按照新的中序遍历顺序合并即可（这里是先一和三，然后二，最后四）。

然后就没了。

```cpp
struct FHQ {
    int idx = 0 ,rt = 0 ,ls[N] ,rs[N] ,sz[N] ;
    int val[N] ,pri[N] ,add[N] ,mn[N] ; bool rev[N];

    inline int newnode(int v){
        return val[++ idx] = v ,pri[idx] = rand() ,mn[idx] = v ,sz[idx] = 1 ,idx;
    }

    inline void pushup(int u){
        mn[u] = min(min(mn[ls[u]] ,val[u]) ,mn[rs[u]]) ;
        sz[u] = sz[ls[u]] + sz[rs[u]] + 1;
    }

    inline void pushdown(int u) {
        if(rev[u]) {
            swap(ls[u] ,rs[u]);
            if(ls[u]) rev[ls[u]] ^= 1 ;
            if(rs[u]) rev[rs[u]] ^= 1 ;
            rev[u] = 0 ;
        }
		
		if(add[u]) {
            if(ls[u]){
                add[ls[u]] += add[u] ;
                mn[ls[u]] += add[u] ;
                val[ls[u]] += add[u];
            }
            if(rs[u]){
                add[rs[u]] += add[u] ;
                mn[rs[u]] += add[u] ;
                val[rs[u]] += add[u];
            }
            add[u] = 0 ;
        }
    }
    
    inline void split(int u ,int v ,int &x ,int &y){
        if(!u){x = y = 0 ; return ;}
        pushdown(u);
        if(sz[ls[u]] < v) {
            x = u ;
            split(rs[x] ,v - sz[ls[u]] - 1 ,rs[x] ,y);
        } else {
            y = u ;
            split(ls[y] ,v ,x ,ls[y]);
        }
        pushup(u);
    } inline int merge(int x ,int y){
        if(!x || !y) return x | y;
        if(pri[x] < pri[y]) {
            pushdown(x);
            rs[x] = merge(rs[x] ,y);
            pushup(x);
            return x;
        } else {
            pushdown(y);
            ls[y] = merge(x ,ls[y]);
            pushup(y);
            return y ;
        }
    }

    inline void insert(int p ,int v){
        int x ,y ,z = newnode(v);
        
        split(rt ,p ,x ,y);
        rt = merge(merge(x ,z) ,y);

    }

    inline void del(int p){
        int x ,y ,z;
        split(rt ,p ,x ,z);
        split(x ,p - 1 ,x ,y);
        rt = merge(x ,z);
    }

    inline void qmin(int l ,int r){
        int x ,y ,z;
        split(rt ,r ,x ,z);
        split(x ,l - 1 ,x ,y);
        writeln(mn[y]);
        rt = merge(merge(x ,y) ,z);
    }

    inline void reverse(int l ,int r){
        int x ,y ,z;
        split(rt ,r ,x ,z);
        split(x ,l - 1 ,x ,y);
        rev[y] ^= 1 ; 
        rt = merge(merge(x ,y) ,z);
    }

    inline void Add(int l ,int r ,int v){
        int x ,y ,z;
        split(rt ,r ,x ,z);
        split(x ,l - 1 ,x ,y);
        add[y] += v ,val[y] += v ,mn[y] += v;
        rt = merge(merge(x ,y) ,z);
    }

    inline void revolve(int l ,int r ,int T){
        T %= (r - l + 1);
        if(!T) return ;
        
        // 交换区间 [l ,r - T] ,[r - T + 1 ,r]
        int x ,y ,z ,xyz;

        split(rt ,r ,x ,xyz);
        split(x ,r - T ,x ,z);
        split(x ,l - 1 ,x ,y);

        rt = merge(merge(merge(x ,z) ,y) ,xyz);
    }
    
} tr;

namespace lolcrying {

    signed main(){
        srand(time(NULL));
        
        n = read() ;
        tr.mn[0] = inf;
        
		up(i ,1 ,n) {
			int x = read();
			tr.insert(i - 1 ,x);
            // tr.qmin(1 ,i);
		}
		
		m = read();

        while(m --) {
            string s;
            cin >> s;
            if(s == "ADD") {
                int l = read() ,r = read() ,delta = read();
                tr.Add(l ,r ,delta);
            } else if(s == "REVERSE") {
                int l = read() ,r = read();
                tr.reverse(l ,r);
            } else if(s == "REVOLVE") {
                int l = read() ,r = read() ,T = read();
                tr.revolve(l ,r ,T);
            } else if(s == "INSERT") {
                int p = read() ,x = read();
                tr.insert(p ,x);
            } else if(s == "DELETE") {
                int p = read();
                tr.del(p);
            } else {
                int l = read() ,r = read();
                tr.qmin(l ,r);
            }
        }
        
    	return 0 ;
	}

}
```
