~~闲着没事~~用 `Java` 写个大模拟。

## 题意

一个平台上有若干个方块，从 $9$ 个方向可能有三种颜色的光打来，要求我们求出上色之后的图。

## 15 pts

直接将原始的方块映射到图上即可。首先我们通过找规律可得整张图的长和宽，令长为 $H$ 宽为 $W$，则有 $\displaystyle H=\max_{1\le i\le n,1\le j\le m,h_{i,j}>0}{4\left(n-i\right)+8h_{i,j}+5}$ 且 $\displaystyle W=\max_{1\le i\le n,1\le j\le m,h_{i,j}>0}{4\left(n-i\right)+8j+5}$。每次将方块放到图上时，枚举 $k$ 从 $1$ 到 $\max{h_{i,j}}$、$i$ 从 $1$ 到 $n$ 和 $j$ 从 $1$ 到 $m$，每次对块 $\left(i,j,k\right)$ 找到映射的位置即可。

## 上色

发现需要上色的有 $3$ 面 $12$ 个区域，我们考虑九个方向的上色情况。假设俯视、正视、右视时该面的下区域、上区域、左区域、右区域分别为 $1,2,3,4$ 区域。设当前考虑到了位置为 $\left(x,y,z\right)$ 的块。

首先我们先考虑把这十二个区间标记出来，存在数组里：

```java
public static final P[][][] pos = new P[][][]{{},
        {
        {},
        {Pr(2, 3), Pr(2, 4), Pr(2, 5), Pr(2, 6), Pr(2, 7), Pr(3, 4), Pr(3, 5), Pr(3, 6), Pr(4, 5)}, // down
        {Pr(8, 3), Pr(8, 4), Pr(8, 5), Pr(8, 6), Pr(8, 7), Pr(7, 4), Pr(7, 5), Pr(7, 6), Pr(6, 5)}, // up
        {Pr(3, 2), Pr(4, 2), Pr(4, 3), Pr(5, 2), Pr(5, 3), Pr(5, 4), Pr(6, 2), Pr(6, 3), Pr(7, 2)}, // left
        {Pr(3, 8), Pr(4, 8), Pr(4, 7), Pr(5, 8), Pr(5, 7), Pr(5, 6), Pr(6, 8), Pr(6, 7), Pr(7, 8)}  // right
                // front
}, {
        {},
        {Pr(3, 10), Pr(4, 11), Pr(5, 12)}, // down
        {Pr(9, 10), Pr(10, 11), Pr(11, 12)}, // up
        {Pr(5, 10), Pr(6, 10), Pr(7, 10)}, // left
        {Pr(7, 12), Pr(8, 12), Pr(9, 12)} // right
                // right
}, {
        {},
        {Pr(10, 4), Pr(10, 5), Pr(10, 6), Pr(10, 7)}, // down
        {Pr(12, 7), Pr(12, 8), Pr(12, 9), Pr(12, 10)}, // up
        {Pr(11, 4), Pr(11, 5), Pr(12, 5)}, // left
        {Pr(11, 9), Pr(11, 10), Pr(10, 9)} // right
                // up
}};
```

我们直接考虑这 $12$ 个区域，我们发现可能有这几种覆盖方式：

1. ![](https://cdn.luogu.com.cn/upload/image_hosting/6g3i7v35.webp)

2. ![](https://cdn.luogu.com.cn/upload/image_hosting/yik6l8hx.webp)

3. ![](https://cdn.luogu.com.cn/upload/image_hosting/msih4ja2.webp)

4. ![](https://cdn.luogu.com.cn/upload/image_hosting/nr1gbd45.webp)

5. ![](https://cdn.luogu.com.cn/upload/image_hosting/k7yk55e9.webp)

6. ![](https://cdn.luogu.com.cn/upload/image_hosting/7wqk6jpa.webp)

7. ![](https://cdn.luogu.com.cn/upload/image_hosting/92pfhb66.webp)

有的图比较诡异，能看出来先后位置就行。

每种覆盖很容易得出位置偏移量和覆盖的区域，直接枚举该方向上有没有遮挡然后更新。不过我们注意到对每个块都检查其特定方向上有没有块复杂度可达 $10^8$ 的量级，十分不友好，所以我们上色时直接枚举有面露出来的就行了。

## 代码

主函数：

```java
public static void main(String[] args) {
    Scanner scanner = new Scanner(System.in);
    n = scanner.nextInt();
    m = scanner.nextInt();
    map = new int[n + 1][m + 1];
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= m; j++) {
            int hi = scanner.nextInt();
            map[i][j] = hi;
            if (hi > MAX_H) MAX_H = hi;
            
            if (hi > 0 && H < (n - i) * 4 + (8 * hi + 5)) H = (n - i) * 4 + (8 * hi + 5);
            if (hi > 0 && W < 4 * (n - i) + 5 + 8 * j) W = 4 * (n - i) + 5 + 8 * j;
        }
    }
    init();
    for (int i = 1; i <= 3; i++) {
        String s = scanner.next();
        s = " " + s;
        direct[i] = s.toCharArray();
    }
    applyG();
    output();
}
```

初始化：

```java
public static void init() {
    graph = new char[H + 1][W + 1];
    for (int i = 0; i <= H; i++) Arrays.fill(graph[i], ' ');
}
```

上色：

```java
public static void applyG() {
    for (int k = 1; k <= MAX_H; k++)
        for (int i = 1; i <= n; i++)
            for (int j = 1; j <= m; j++)
                if (map[i][j] >= k) {
                    if (map[i][j] > k && i < n && map[i + 1][j] >= k && j < m && map[i][j + 1] >= k) continue;
                    applyColor(i, j, k);
                }
}
```

映射：

```java
public static void apply(int x, int y, int z, char[][] bl) {
    int pos_x = 4 * (n - x) + 1 + 8 * (z - 1), pos_y = 4 * (n - x) + 1 + 8 * (y - 1);
    for (int i = 1; i <= 13; i++) {
        char[] row = bl[i];
        for (int j = 1; j <= 13; j++) {
            char c = row[j - 1];
            if (c != '?') graph[i + pos_x - 1][j + pos_y - 1] = c;
        }
    }
}
```

上色时对应的区域：

```java
public static void addColor(int side, int dic, char[][] s, char c) {
    for (P p : pos[side][dic]) {
        int x = p.x, y = p.y;
        s[x][y - 1] = colorA(s[x][y - 1], c);
    }
}
```

颜色叠加：

```java
public static char colorA(char a, char b) {
    if (a == 'K') return b;
    if (a == 'W') return 'W';
    if (a == 'R') {
        if (b == 'G') return 'Y';
        if (b == 'B') return 'P';
    }
    if (a == 'G') {
        if (b == 'R') return 'Y';
        if (b == 'B') return 'C';
    }
    if (a == 'B') {
        if (b == 'R') return 'P';
        if (b == 'G') return 'C';
    }
    if (a == 'P' && b == 'G') return 'W';
    if (a == 'Y' && b == 'B') return 'W';
    if (a == 'C' && b == 'R') return 'W';
    return a;
}
```

**枚举**：

每一个方向都得考虑第 $7$ 种覆盖（也就是全覆盖）。

```java
public static void applyColor(int x, int y, int z) {
    char[][] bl = TL.get();
    for (int i = 1; i < block.length; i++)
        System.arraycopy(block[i], 0, bl[i], 0, block[i].length);
    boolean flag = true, flag2 = true;
```

西北方。考虑第 $3,4,5,6$ 种覆盖：

```java
    if (direct[1][1] != '*') {
        for (int i = x - 1; i >= 1 && z + x - i <= MAX_H && y - x + i >= 1; i--)
            if (map[i][y - x + i] >= z + x - i) {
                flag2 = false;
                break;
            }
        for (int i = x - 1; i >= 1 && z + x - i <= MAX_H && y - x + i + 1 >= 1; i--)
            if (map[i][y - x + i + 1] >= z + x - i) {
                flag = false;
                break;
            }
        if (flag && flag2 && map[x][y] == z) {
            addColor(3, 2, bl, direct[1][1]);
            addColor(3, 4, bl, direct[1][1]);
        }
        flag = true;
        for (int i = y - 1; i >= 1 && z + y - i <= MAX_H && x - y + i + 1 >= 1; i--)
            if (map[x - y + i + 1][i] >= z + y - i) {
                flag = false;
                break;
            }
        if (flag && flag2 && map[x][y] == z) {
            addColor(3, 1, bl, direct[1][1]);
            addColor(3, 3, bl, direct[1][1]);
        }
    }
    
```

北方。考虑第 $6$ 种覆盖：

```java
    if (direct[1][2] != '*') {
        flag = true;
        for (int i = x - 1; i >= 1 && z + x - i <= MAX_H; i--)
            if (map[i][y] >= z + x - i) {
                flag = false;
                break;
            }
        if (flag && map[x][y] == z) {
            addColor(3, 2, bl, direct[1][2]);
            addColor(3, 4, bl, direct[1][2]);
            addColor(3, 1, bl, direct[1][2]);
            addColor(3, 3, bl, direct[1][2]);
        }
    }
```

东北方。考虑第 $2,3,4,5,6$ 种覆盖：

```java
    if (direct[1][3] != '*') {
        flag = true;
        flag2 = true;
        for (int i = x - 1; i >= 1 && z + x - i <= MAX_H && y + x - i <= m; i--)
            if (map[i][y + x - i] >= z + x - i) {
                flag2 = false;
                break;
            }
        for (int i = x - 1; i >= 1 && z + x - i <= MAX_H && y + x - i - 1 <= m; i--)
            if (map[i][y + x - i - 1] >= z + x - i) {
                flag = false;
                break;
            }
        if (flag && flag2) {
            addColor(3, 2, bl, direct[1][3]);
            addColor(3, 3, bl, direct[1][3]);
        }
        flag = true;
        for (int i = y + 1; i <= m && z + i - y <= MAX_H && x - i + y + 1 >= 1; i++)
            if (map[x - i + y + 1][i] >= z + i - y) {
                flag = false;
                break;
            }
        if (flag && flag2) {
            addColor(3, 1, bl, direct[1][3]);
            addColor(3, 4, bl, direct[1][3]);
        }
        boolean flag3 = true;
        flag = true;
        for (int i = y + 1; i <= m && z + i - y - 1 <= MAX_H && x - i + y + 1 >= 1; i++)
            if (map[x - i + y + 1][i] >= z + i - y - 1) {
                flag3 = false;
                break;
            }
        for (int i = x - 1; i >= 1 && y - i + x <= m && z + x - i - 1 <= MAX_H; i--)
            if (map[i][y + x - i] >= z + x - i - 1) {
                flag = false;
                break;
            }
        if (flag && flag3 && flag2) {
            addColor(2, 1, bl, direct[1][3]);
            addColor(2, 4, bl, direct[1][3]);
        }
        flag = true;
        for (int i = y + 1; i <= m && z + i - y <= MAX_H && x - i + y + 1 >= 1; i++)
            if (map[x - i + y + 1][i] >= z + i - y) {
                flag = false;
                break;
            }
        if (flag && flag3 && flag2) {
            addColor(2, 2, bl, direct[1][3]);
            addColor(2, 3, bl, direct[1][3]);
        }
    }
```

西方。考虑第 $6$ 种覆盖：

```java
    if (direct[2][1] != '*') {
        flag = true;
        for (int i = y - 1; i >= 1 && z + y - i <= MAX_H; i--)
            if (map[x][i] >= z + y - i) {
                flag = false;
                break;
            }
        if (flag) {
            addColor(3, 2, bl, direct[2][1]);
            addColor(3, 4, bl, direct[2][1]);
            addColor(3, 1, bl, direct[2][1]);
            addColor(3, 3, bl, direct[2][1]);
        }
    }
```

正上方。考虑第 $6$ 种覆盖：

```java
    if (direct[2][2] != '*')
        if (map[x][y] == z) {
            addColor(3, 2, bl, direct[2][2]);
            addColor(3, 4, bl, direct[2][2]);
            addColor(3, 1, bl, direct[2][2]);
            addColor(3, 3, bl, direct[2][2]);
        }
```

东方。考虑第 $3,6$ 种覆盖：

```java
    if (direct[2][3] != '*') {
        flag = true;
        for (int i = y + 1; i <= m && z + i - y <= MAX_H; i++)
            if (map[x][i] >= z + i - y) {
                flag = false;
                break;
            }
        if (flag) {
            addColor(3, 2, bl, direct[2][3]);
            addColor(3, 4, bl, direct[2][3]);
            addColor(3, 1, bl, direct[2][3]);
            addColor(3, 3, bl, direct[2][3]);
        }
        flag = true;
        for (int i = y + 1; i <= m && z + i - y - 1 <= MAX_H; i++)
            if (map[x][i] >= z + i - y - 1) {
                flag = false;
                break;
            }
        if (flag) {
            addColor(2, 1, bl, direct[2][3]);
            addColor(2, 2, bl, direct[2][3]);
            addColor(2, 3, bl, direct[2][3]);
            addColor(2, 4, bl, direct[2][3]);
        }
    }
```

西南方。考虑第 $1,2,4,5,6$ 种覆盖：

```java
    if (direct[3][1] != '*') {
        flag = true;
        flag2 = true;
        for (int i = y - 1; i >= 1 && x + y - i <= n && z + y - i <= MAX_H; i--)
            if (map[x + y - i][i] >= z + y - i) {
                flag2 = false;
                break;
            }
        if (flag2) {
            for (int i = y - 1; i >= 1 && x + y - i - 1 <= n && z + y - i <= MAX_H; i--)
                if (map[x + y - i - 1][i] >= z + y - i) {
                    flag = false;
                    break;
                }
            if (flag) {
                addColor(3, 2, bl, direct[3][1]);
                addColor(3, 3, bl, direct[3][1]);
            }
            flag = true;
            for (int i = x + 1; i <= n && y - i + x + 1 >= 1 && z + i - x <= MAX_H; i++)
                if (map[i][y + x - i + 1] >= z + i - x) {
                    flag = false;
                    break;
                }
            if (flag) {
                addColor(3, 1, bl, direct[3][1]);
                addColor(3, 4, bl, direct[3][1]);
            }
            boolean flag3 = true;
            flag = true;
            for (int i = x + 1; i <= n && z + i - x - 1 <= MAX_H && y + x - i + 1 >= 1; i++)
                if (map[i][y - i + x + 1] >= z - x + i - 1) {
                    flag3 = false;
                    break;
                }
            for (int i = x + 1; i <= n && z + i - x <= MAX_H && y + x - i + 1 >= 1; i++)
                if (map[i][y - i + x + 1] >= z - x + i) {
                    flag = false;
                    break;
                }
            if (flag3 && flag) {
                addColor(1, 2, bl, direct[3][1]);
                addColor(1, 4, bl, direct[3][1]);
            }
            flag = true;
            for (int i = y - 1; i >= 1 && z + y - i - 1 <= MAX_H && x + y - i <= n; i--)
                if (map[x + y - i][i] >= z + y - i - 1) {
                    flag = false;
                    break;
                }
            if (flag3 && flag) {
                addColor(1, 1, bl, direct[3][1]);
                addColor(1, 3, bl, direct[3][1]);
            }
        }
    }
```

南方。考虑第 $1,6$ 种覆盖：

```java
    if (direct[3][2] != '*') {
        flag = true;
        flag2 = (map[x][y] == z);
        for (int i = x + 1; i <= n && z + i - x <= MAX_H; i++)
            if (map[i][y] >= z + i - x) {
                flag = false;
                break;
            }
        if (flag && flag2) {
            addColor(3, 1, bl, direct[3][2]);
            addColor(3, 2, bl, direct[3][2]);
            addColor(3, 3, bl, direct[3][2]);
            addColor(3, 4, bl, direct[3][2]);
        }
        flag = true;
        for (int i = x + 1; i <= n && z + i - x - 1 <= MAX_H; i++)
            if (map[i][y] >= z + i - x - 1) {
                flag = false;
                break;
            }
        if (flag) {
            addColor(1, 1, bl, direct[3][2]);
            addColor(1, 2, bl, direct[3][2]);
            addColor(1, 3, bl, direct[3][2]);
            addColor(1, 4, bl, direct[3][2]);
        }
    }
```

东南方，最复杂的一个。考虑第 $1,2,3,4,5,6$ 种覆盖：

```java
    if (direct[3][3] != '*') {
        flag2 = true;
        for (int i = x + 1; i <= n && y + i - x <= m && z + i - x <= MAX_H; i++)
            if (map[i][y + i - x] >= z + i - x) {
                flag2 = false;
                break;
            }
        if (flag2) {
            boolean flag31 = true, flag32 = true, flag33 = true; // u l r
            for (int i = x; i <= n && y + i - x <= m && z + i - x + 1 <= MAX_H; i++)
                if (map[i][y + i - x] >= z + i - x + 1) {
                    flag31 = false;
                    break;
                }
            for (int i = x + 1; i <= n && y + i - x - 1 <= m && z + i - x - 1 <= MAX_H; i++)
                if (map[i][y + i - x - 1] >= z + i - x - 1) {
                    flag32 = false;
                    break;
                }
            for (int i = y + 1; i <= m && x + i - y - 1 <= n && z + i - y - 1 <= MAX_H; i++)
                if (map[x + i - y - 1][i] >= z + i - y - 1) {
                    flag33 = false;
                    break;
                }
            flag = true;
            for (int i = y + 1; i <= m && x + i - y - 1 <= n && z + i - y <= MAX_H; i++)
                if (map[x + i - y - 1][i] >= z + i - y) {
                    flag = false;
                    break;
                }
            if (flag && flag31) {
                addColor(3, 2, bl, direct[3][3]);
                addColor(3, 4, bl, direct[3][3]);
            }
            if (flag && flag33) {
                addColor(2, 2, bl, direct[3][3]);
                addColor(2, 4, bl, direct[3][3]);
            }
            flag = true;
            for (int i = x + 1; i <= n && y + i - x <= m && z + i - x - 1 <= MAX_H; i++)
                if (map[i][y + i - x] >= z + i - x - 1) {
                    flag = false;
                    break;
                }
            if (flag && flag32) {
                addColor(1, 1, bl, direct[3][3]);
                addColor(1, 4, bl, direct[3][3]);
            }
            if (flag && flag33) {
                addColor(2, 1, bl, direct[3][3]);
                addColor(2, 3, bl, direct[3][3]);
            }
            flag = true;
            for (int i = x + 1; i <= n && y + i - x - 1 <= m && z + i - x <= MAX_H; i++)
                if (map[i][y + i - x - 1] >= z + i - x) {
                    flag = false;
                    break;
                }
            if (flag && flag31) {
                addColor(3, 1, bl, direct[3][3]);
                addColor(3, 3, bl, direct[3][3]);
            }
            if (flag && flag32) {
                addColor(1, 2, bl, direct[3][3]);
                addColor(1, 3, bl, direct[3][3]);
            }
        }
    }
    apply(x, y, z, bl);
}
```

输出：

```java
public static void output() {
    StringBuilder sb = new StringBuilder((W + 1) * (H + 1) + 16);
    for (int i = H; i >= 1; i--) {
        for (int j = 1; j <= W; j++) sb.append(graph[i][j]);
        sb.append('\n');
    }
    System.out.print(sb);
}
```

:::success[AC Code]
```java line-numbers
import java.util.Arrays;
import java.util.Scanner;

public class Main {
    public record P(int x, int y) {
    }

    public static P Pr(int a, int b) { return new P(a, b); }

    public static char[][] graph;
    public static int[][] map;
    public static int n;
    public static int m;
    public static int H;
    public static int W;
    public static int MAX_H = 0;
    public static char[][] direct = new char[4][4];
    public static final char[][] block = new char[][]{"".toCharArray(), "+-------+????".toCharArray(), "|/KKKKK\\|/???".toCharArray(), "|K/KKK\\K|K/??".toCharArray(), "|KK/K\\KK|/K/?".toCharArray(), "|KKKXKKK|K'K+".toCharArray(), "|KK\\K/KK|K:\\|".toCharArray(), "|K\\KKK/K|K*K|".toCharArray(), "|\\KKKKK/|\\:K|".toCharArray(), "+-------+K.K|".toCharArray(), "?/.KKKK\\K/K/|".toCharArray(), "??/KK.*'KK/K|".toCharArray(), "???/K\\KKKK'/|".toCharArray(), "????+-------+".toCharArray()};

    public static final P[][][] pos = new P[][][]{{},
            {
            {},
            {Pr(2, 3), Pr(2, 4), Pr(2, 5), Pr(2, 6), Pr(2, 7), Pr(3, 4), Pr(3, 5), Pr(3, 6), Pr(4, 5)}, // down
            {Pr(8, 3), Pr(8, 4), Pr(8, 5), Pr(8, 6), Pr(8, 7), Pr(7, 4), Pr(7, 5), Pr(7, 6), Pr(6, 5)}, // up
            {Pr(3, 2), Pr(4, 2), Pr(4, 3), Pr(5, 2), Pr(5, 3), Pr(5, 4), Pr(6, 2), Pr(6, 3), Pr(7, 2)}, // left
            {Pr(3, 8), Pr(4, 8), Pr(4, 7), Pr(5, 8), Pr(5, 7), Pr(5, 6), Pr(6, 8), Pr(6, 7), Pr(7, 8)}  // right
                    // front
    }, {
            {},
            {Pr(3, 10), Pr(4, 11), Pr(5, 12)}, // down
            {Pr(9, 10), Pr(10, 11), Pr(11, 12)}, // up
            {Pr(5, 10), Pr(6, 10), Pr(7, 10)}, // left
            {Pr(7, 12), Pr(8, 12), Pr(9, 12)} // right
                    // right
    }, {
            {},
            {Pr(10, 4), Pr(10, 5), Pr(10, 6), Pr(10, 7)}, // down
            {Pr(12, 7), Pr(12, 8), Pr(12, 9), Pr(12, 10)}, // up
            {Pr(11, 4), Pr(11, 5), Pr(12, 5)}, // left
            {Pr(11, 9), Pr(11, 10), Pr(10, 9)} // right
                    // up
    }};

    public static char colorA(char a, char b) {
        if (a == 'K') return b;
        if (a == 'W') return 'W';
        if (a == 'R') {
            if (b == 'G') return 'Y';
            if (b == 'B') return 'P';
        }
        if (a == 'G') {
            if (b == 'R') return 'Y';
            if (b == 'B') return 'C';
        }
        if (a == 'B') {
            if (b == 'R') return 'P';
            if (b == 'G') return 'C';
        }
        if (a == 'P' && b == 'G') return 'W';
        if (a == 'Y' && b == 'B') return 'W';
        if (a == 'C' && b == 'R') return 'W';
        return a;
    }

    public static void addColor(int side, int dic, char[][] s, char c) {
        for (P p : pos[side][dic]) {
            int x = p.x, y = p.y;
            s[x][y - 1] = colorA(s[x][y - 1], c);
        }
    }

    private static final ThreadLocal<char[][]> TL = ThreadLocal.withInitial(() -> {
        char[][] copy = new char[block.length][];
        for (int i = 1; i < block.length; i++) copy[i] = block[i].clone();
        return copy;
    });

    public static void applyColor(int x, int y, int z) {
        char[][] bl = TL.get();
        for (int i = 1; i < block.length; i++)
            System.arraycopy(block[i], 0, bl[i], 0, block[i].length);
        boolean flag = true, flag2 = true;
        if (direct[1][1] != '*') {
            for (int i = x - 1; i >= 1 && z + x - i <= MAX_H && y - x + i >= 1; i--) if (map[i][y - x + i] >= z + x - i) {
                flag2 = false; break; }
            for (int i = x - 1; i >= 1 && z + x - i <= MAX_H && y - x + i + 1 >= 1; i--) if (map[i][y - x + i + 1] >= z + x - i) { flag = false; break; }
            if (flag && flag2 && map[x][y] == z) { addColor(3, 2, bl, direct[1][1]); addColor(3, 4, bl, direct[1][1]); }
            flag = true;
            for (int i = y - 1; i >= 1 && z + y - i <= MAX_H && x - y + i + 1 >= 1; i--) if (map[x - y + i + 1][i] >= z + y - i) { flag = false; break; }
            if (flag && flag2 && map[x][y] == z) { addColor(3, 1, bl, direct[1][1]); addColor(3, 3, bl, direct[1][1]); }
        }
        if (direct[1][2] != '*') {
            flag = true;
            for (int i = x - 1; i >= 1 && z + x - i <= MAX_H; i--) if (map[i][y] >= z + x - i) { flag = false; break; }
            if (flag && map[x][y] == z) { addColor(3, 2, bl, direct[1][2]); addColor(3, 4, bl, direct[1][2]); addColor(3, 1, bl, direct[1][2]); addColor(3, 3, bl, direct[1][2]); }
        }
        if (direct[1][3] != '*') {
            flag = true; flag2 = true;
            for (int i = x - 1; i >= 1 && z + x - i <= MAX_H && y + x - i <= m; i--) if (map[i][y + x - i] >= z + x - i) { flag2 = false; break; }
            for (int i = x - 1; i >= 1 && z + x - i <= MAX_H && y + x - i - 1 <= m; i--) if (map[i][y + x - i - 1] >= z + x - i) { flag = false; break; }
            if (flag && flag2) { addColor(3, 2, bl, direct[1][3]); addColor(3, 3, bl, direct[1][3]); }
            flag = true;
            for (int i = y + 1; i <= m && z + i - y <= MAX_H && x - i + y + 1 >= 1; i++) if (map[x - i + y + 1][i] >= z + i - y) { flag = false; break; }
            if (flag && flag2) { addColor(3, 1, bl, direct[1][3]); addColor(3, 4, bl, direct[1][3]); }
            boolean flag3 = true; flag = true;
            for (int i = y + 1; i <= m && z + i - y - 1 <= MAX_H && x - i + y + 1 >= 1; i++) if (map[x - i + y + 1][i] >= z + i - y - 1) { flag3 = false; break; }
            for (int i = x - 1; i >= 1 && y - i + x <= m && z + x - i - 1 <= MAX_H; i--) if (map[i][y + x - i] >= z + x - i - 1) { flag = false; break;}
            if (flag && flag3 && flag2) { addColor(2, 1, bl, direct[1][3]); addColor(2, 4, bl, direct[1][3]); }
            flag = true;
            for (int i = y + 1; i <= m && z + i - y <= MAX_H && x - i + y + 1 >= 1; i++) if (map[x - i + y + 1][i] >= z + i - y) { flag = false; break; }
            if (flag && flag3 && flag2) { addColor(2, 2, bl, direct[1][3]); addColor(2, 3, bl, direct[1][3]); }
        }
        if (direct[2][1] != '*') {
            flag = true;
            for (int i = y - 1; i >= 1 && z + y - i <= MAX_H; i--) if (map[x][i] >= z + y - i) { flag = false; break; }
            if (flag) { addColor(3, 2, bl, direct[2][1]); addColor(3, 4, bl, direct[2][1]); addColor(3, 1, bl, direct[2][1]); addColor(3, 3, bl, direct[2][1]); }
        }
        if (direct[2][2] != '*')
            if (map[x][y] == z) { addColor(3, 2, bl, direct[2][2]); addColor(3, 4, bl, direct[2][2]); addColor(3, 1, bl, direct[2][2]); addColor(3, 3, bl, direct[2][2]); }
        if (direct[2][3] != '*') {
            flag = true;
            for (int i = y + 1; i <= m && z + i - y <= MAX_H; i++) if (map[x][i] >= z + i - y) { flag = false; break; }
            if (flag) { addColor(3, 2, bl, direct[2][3]); addColor(3, 4, bl, direct[2][3]); addColor(3, 1, bl, direct[2][3]); addColor(3, 3, bl, direct[2][3]); }
            flag = true;
            for (int i = y + 1; i <= m && z + i - y - 1 <= MAX_H; i++) if (map[x][i] >= z + i - y - 1) { flag = false; break; }
            if (flag) { addColor(2, 1, bl, direct[2][3]); addColor(2, 2, bl, direct[2][3]); addColor(2, 3, bl, direct[2][3]); addColor(2, 4, bl, direct[2][3]); }
        }
        if (direct[3][1] != '*') {
            flag = true;
            flag2 = true;
            for (int i = y - 1; i >= 1 && x + y - i <= n && z + y - i <= MAX_H; i--) if (map[x + y - i][i] >= z + y - i) { flag2 = false; break; }
            if (flag2) {
                for (int i = y - 1; i >= 1 && x + y - i - 1 <= n && z + y - i <= MAX_H; i--) if (map[x + y - i - 1][i] >= z + y - i) { flag = false; break; }
                if (flag) { addColor(3, 2, bl, direct[3][1]); addColor(3, 3, bl, direct[3][1]); }
                flag = true;
                for (int i = x + 1; i <= n && y - i + x + 1 >= 1 && z + i - x <= MAX_H; i++) if (map[i][y + x - i + 1] >= z + i - x) { flag = false; break; }
                if (flag) { addColor(3, 1, bl, direct[3][1]); addColor(3, 4, bl, direct[3][1]); }
                boolean flag3 = true;
                flag = true;
                for (int i = x + 1; i <= n && z + i - x - 1 <= MAX_H && y + x - i + 1 >= 1; i++) if (map[i][y - i + x + 1] >= z - x + i - 1) { flag3 = false; break; }
                for (int i = x + 1; i <= n && z + i - x <= MAX_H && y + x - i + 1 >= 1; i++) if (map[i][y - i + x + 1] >= z - x + i) { flag = false; break; }
                if (flag3 && flag) { addColor(1, 2, bl, direct[3][1]); addColor(1, 4, bl, direct[3][1]); }
                flag = true;
                for (int i = y - 1; i >= 1 && z + y - i - 1 <= MAX_H && x + y - i <= n; i--) if (map[x + y - i][i] >= z + y - i - 1) { flag = false; break; }
                if (flag3 && flag) { addColor(1, 1, bl, direct[3][1]); addColor(1, 3, bl, direct[3][1]); }
            }
        }
        if (direct[3][2] != '*') {
            flag = true;
            flag2 = (map[x][y] == z);
            for (int i = x + 1; i <= n && z + i - x <= MAX_H; i++) if (map[i][y] >= z + i - x) { flag = false; break; }
            if (flag && flag2) { addColor(3, 1, bl, direct[3][2]); addColor(3, 2, bl, direct[3][2]); addColor(3, 3, bl, direct[3][2]); addColor(3, 4, bl, direct[3][2]); }
            flag = true;
            for (int i = x + 1; i <= n && z + i - x - 1 <= MAX_H; i++) if (map[i][y] >= z + i - x - 1) { flag = false; break; }
            if (flag) { addColor(1, 1, bl, direct[3][2]); addColor(1, 2, bl, direct[3][2]); addColor(1, 3, bl, direct[3][2]); addColor(1, 4, bl, direct[3][2]); }
        }
        if (direct[3][3] != '*') {
            flag2 = true;
            for (int i = x + 1; i <= n && y + i - x <= m && z + i - x <= MAX_H; i++) if (map[i][y + i - x] >= z + i - x) { flag2 = false; break; }
            if (flag2) {
                boolean flag31 = true , flag32 = true, flag33 = true; // u l r
                for (int i = x; i <= n && y + i - x <= m && z + i - x + 1 <= MAX_H; i++) if (map[i][y + i - x] >= z + i - x + 1) { flag31 = false; break; }
                for (int i = x + 1; i <= n && y + i - x - 1 <= m && z + i - x - 1 <= MAX_H; i++) if (map[i][y + i - x - 1] >= z + i - x - 1) { flag32 = false; break; }
                for (int i = y + 1; i <= m && x + i - y - 1 <= n && z + i - y - 1 <= MAX_H; i++) if (map[x + i - y - 1][i] >= z + i - y - 1) { flag33 = false; break; }
                flag = true;
                for (int i = y + 1; i <= m && x + i - y - 1 <= n && z + i - y <= MAX_H; i++) if (map[x + i - y - 1][i] >= z + i - y) { flag = false; break; }
                if (flag && flag31) { addColor(3, 2, bl, direct[3][3]); addColor(3, 4, bl, direct[3][3]); }
                if (flag && flag33) { addColor(2, 2, bl, direct[3][3]); addColor(2, 4, bl, direct[3][3]); }
                flag = true;
                for (int i = x + 1; i <= n && y + i - x <= m && z + i - x - 1 <= MAX_H; i++) if (map[i][y + i - x] >= z + i - x - 1) { flag = false; break; }
                if (flag && flag32) { addColor(1, 1, bl, direct[3][3]); addColor(1, 4, bl, direct[3][3]); }
                if (flag && flag33) { addColor(2, 1, bl, direct[3][3]); addColor(2, 3, bl, direct[3][3]); }
                flag = true;
                for (int i = x + 1; i <= n && y + i - x - 1 <= m && z + i - x <= MAX_H; i++) if (map[i][y + i - x - 1] >= z + i - x) { flag = false; break; }
                if (flag && flag31) { addColor(3, 1, bl, direct[3][3]); addColor(3, 3, bl, direct[3][3]); }
                if (flag && flag32) { addColor(1, 2, bl, direct[3][3]); addColor(1, 3, bl, direct[3][3]); }
            }
        }
        apply(x, y, z, bl);
    }

    public static void apply(int x, int y, int z, char[][] bl) {
        int pos_x = 4 * (n - x) + 1 + 8 * (z - 1), pos_y = 4 * (n - x) + 1 + 8 * (y - 1);
        for (int i = 1; i <= 13; i++) {
            char[] row = bl[i];
            for (int j = 1; j <= 13; j++) {
                char c = row[j - 1];
                if (c != '?') graph[i + pos_x - 1][j + pos_y - 1] = c;
            }
        }
    }

    public static void init() {
        graph = new char[H + 1][W + 1];
        for (int i = 0; i <= H; i++) Arrays.fill(graph[i], ' ');
    }

    public static void applyG() {
        for (int k = 1; k <= MAX_H; k++)
            for (int i = 1; i <= n; i++)
                for (int j = 1; j <= m; j++)
                    if (map[i][j] >= k) {
                        if (map[i][j] > k && i < n && map[i + 1][j] >= k && j < m && map[i][j + 1] >= k) continue;
                        applyColor(i, j, k);
                    }
    }

    public static void output() {
        StringBuilder sb = new StringBuilder((W + 1) * (H + 1) + 16);
        for (int i = H; i >= 1; i--) {
            for (int j = 1; j <= W; j++) sb.append(graph[i][j]);
            sb.append('\n');
        }
        System.out.print(sb);
    }

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        n = scanner.nextInt();
        m = scanner.nextInt();
        map = new int[n + 1][m + 1];
        for (int i = 1; i <= n; i++) {
            for (int j = 1; j <= m; j++) {
                int hi = scanner.nextInt();
                map[i][j] = hi;
                if (hi > MAX_H) MAX_H = hi;
                if (hi > 0 && H < (n - i) * 4 + (8 * hi + 5)) H = (n - i) * 4 + (8 * hi + 5);
                if (hi > 0 && W < 4 * (n - i) + 5 + 8 * j) W = 4 * (n - i) + 5 + 8 * j;
            }
        }
        init();
        for (int i = 1; i <= 3; i++) {
            String s = scanner.next();
            s = " " + s;
            direct[i] = s.toCharArray();
        }
        applyG();
        output();
    }
}
```
:::
