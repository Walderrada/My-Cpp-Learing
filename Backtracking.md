# 核心概念
回溯法在问题的解空间树上，按深度优先策略，从根节点出发搜索解空间树。当搜索到某节点时,先判断该节点是否可能包含问题的解：          
· 如果肯定不包含，则跳过对该节点为根的子树的搜索（剪枝），逐层向其祖先节点回溯；      
· 否则，进入该子树，继续按深度优先策略搜索。      

回溯法三要素：        
1. 定义问题的解空间：解必须是一个 n 元组。        
2. 确定解空间结构：组织成一棵子集树或排列树。        
3. 深度优先搜索 + 剪枝：利用约束函数（合法性）和限界函数（最优性）避免无效搜索。        

# 装载问题
## 问题描述            
有`n`个集装箱，重量分别为w1，w2，...，wn。有两艘轮船，载重量分别为`C1`和`C2`，能否将所有`n`个集装箱全部装进这两艘船？              

## 算法思路          
问题等价于：            
1. 让第一艘船装一部分集装箱，使其总重量尽可能接近但不超过C1，即求第一艘船的最大装载重量W1。            
2.  剩下的集装箱总重量为`总重量 - W1`。          
3. 只要剩下的总重量<=C2，就说明能全部装下，否则装不下。
**本质上是一个重量 = 价值的0-1背包问题**

### 核心变量
cw：当前已经装入第一艘船的重量。          
bestW：目前找到的第一艘船的最大装载重量。          
r：剩余未决策的集装箱的总重量。        
w[i]：第i个集装箱的重量。            
C1：第一艘船载重。            

## 代码实现          
```c
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

int n, C1, C2;
vector<int> w;
int bestW = 0;
int cw = 0;
int r = 0;

void backtrack(int i) {
    if (i == n) {
        bestW = max(bestW, cw);
        return;
    }

    r -= w[i]; // 剩余未考虑重量减少

    // 左分支：装入第一艘船
    if (cw + w[i] <= C1) {
        cw += w[i];
        backtrack(i + 1);
        cw -= w[i]; // 回溯恢复
    }

    // 右分支：不装入第一艘船，做限界剪枝
    if (cw + r > bestW) {
        backtrack(i + 1);
    }

    r += w[i]; // 回溯恢复剩余重量
}

int main() {
    cin >> n >> C1 >> C2;
    w.resize(n);
    for (int i = 0; i < n; i++) {
        cin >> w[i];
        r += w[i];
    }

    backtrack(0);

    // 判断剩下的是否能装进第二艘船
    if (r - bestW <= C2) { // 注意这里 r 在回溯后已恢复为总和
        cout << "可以全部装下，第一艘船装 " << bestW << "，第二艘装 " << r - bestW << endl;
    } else {
        cout << "无法全部装下" << endl;
    }
    return 0;
}
```

## 拓展              
1. 和贪心算法里最优装载问题的区别：          
贪心算法中的最优装载问题求的是装入集装箱数量最多，按照重量从小到大贪心装入即可。          
本问题中要求装入集装箱重量最大，贪心失效，该问题本质是子集和问题，属于NP-Hard问题，没有已知的多项式时间精确贪心策略，必须用回溯法或者分支限界法。            
2. 优化：排序预处理；按重量从大到小排序，重量大的先决策，更早更新bestW，后续限界剪枝更强，大幅提升速度。              

#  符号三角形问题            
## 问题描述            
第一行有`n`个符号，每个符号为`+`或`-`。如果上面相邻两个符号相同，下面就是`+`，不同就是`-`。一共有`n`行，第1行n个...最后一行1个，总计T = n(n+1)/2个。给定n，问有多少种第一行的排列方式，使得整个三角形中`+`和`-`的数量恰好相等。                    

## 算法思想            
1、如果总数为奇数，直接无解，返回0。                
2、将一种解的符号全部取反，可以得到满足条件的另一种解，所以将第一行第一个符号固定为`+`，只搜索剩下`n-1`个位置，最后算出的方案数乘以2就是总方案数。                           
3、维护当前已经产生的`+`的数量`count`和`-`的数量，如果count>T/2，立即剪枝。       
4、第一行每确定一个位置，就能推算出以它为底的斜列（注意是斜列），因此不需要等第一行全填完再去算整个三角形，而是边填边算。这也是他区别于普通子集树的地方。                

## 代码实现
```c
#include <iostream>
#include <vector>

using namespace std;

int n;
int total_symbols;
int half;
int count_plus = 0; // 当前已经统计到的 '+' 的数量
int count_minus = 0; // 当前已经统计到的 '-' 的数量
int ans = 0; // 方案数
// p[i][j] 表示三角形第 i 行第 j 列的符号，1为+，0为-
vector<vector<int>> p;

void backtrack(int t) { // t 表示当前正在决定第一行的第 t 个位置（从 0 开始）
    // 剪枝：如果某一种符号数量已经超过一半，直接砍掉
    if (count_plus > half || count_minus > half) return;

    // 第一行全部确定
    if (t == n) {
        if (count_plus == half) ans++; // 刚好平分，方案+1
        return;
    }

    // 尝试在第一行第 t 个位置放 0(-) 或 1(+)
    for (int val = 0; val <= 1; val++) {
        p[0][t] = val;
        if (val == 1) count_plus++;
        else count_minus++;

        // 增量推算出整个斜列
        // 以第一行第 t 个位置为底，向下推导斜列的符号            
        // r是向下走几层，t-r是该层对应的列号            
        for (int r = 1; r <= t; r++) {
            p[r][t - r] = (p[r-1][t-r] == p[r-1][t-r+1]) ? 1 : 0;
            if (p[r][t-r] == 1) count_plus++;
            else count_minus++;
        }

        // 递归处理下一个位置
        backtrack(t + 1);

        // 回溯恢复现场
        for (int r = 1; r <= t; r++) {
            if (p[r][t-r] == 1) count_plus--;
            else count_minus--;
        }
        if (val == 1) count_plus--;
        else count_minus--;
    }
}

int main() {
    cin >> n;
    total_symbols = n * (n + 1) / 2;
    if (total_symbols % 2 == 1) {
        cout << 0 << endl;
        return 0;
    }

    half = total_symbols / 2;
    p.assign(n, vector<int>(n, 0));

    // 对称性优化：固定第一个符号为 1(+)
    p[0][0] = 1;
    count_plus = 1;
    // 进入回溯时，从位置 1 开始确定第一行
    backtrack(1);
    
    // 因为固定了第一个为 +，对称解数量翻倍
    cout << ans * 2 << endl;

    return 0;
}
```

## 复杂度分析        
时间：最坏情况遍历子集树O(2^n)。但实际上因为对称性和局部数量剪枝，实际搜素时间远小于2^n.每个节点推算斜列是O(n)，总复杂度为O(n 2^n)    
空间：需要二维数组存储三角形，O(n^2)。递归深度O(n)                

## 与普通回溯的区别            
1. 增量构造：不是把第一行填完再验证，而是每填一个就立刻推出下面的一列，尽早剪枝。
2. 双变量计数剪枝：同时维护`+`和`-`的数量，任何一方超过一半立即剪枝。
3. 对称性优化：只搜一半，最后乘2。              


# n后问题            
## 问题描述            
在n×n的棋盘上放置皇后，任何两个皇后不能在同一行或同一列或同一斜线上。求出所有合法的放置方案。            

## 算法思想            
**解空间结构：排列树**
每行必须恰好放一个皇后。        
用一维数组表示解，`x[i]`表示第i行的皇后放置在第`x[i]`列。            
由于不能同列，所以x数组必须是1-n的一个排列。            
因此解空间是一棵排列数，叶子节点数n!            

### 剪枝条件
在`k`行放皇后，列号为`x[k]`。需要与前面已经放好的第`1`到`k-1`行的皇后检查冲突：
1. 不同列：x[k] != x[i]
2. 不同对角线：k - i != abs(x[k] - x[i]) 即行差不能等于列差。    

## 代码实现            
```c
#include <iostream>
#include <vector>
#include <cmath>
using namespace std;

int n;
int count_solutions = 0;
vector<int> x; // x[i] 表示第 i 行的皇后放在哪一列

// 检查在第 k 行放第 col 列是否与前面冲突
bool check(int k, int col) {
    for (int i = 1; i < k; i++) {
        if (x[i] == col) return false; // 同列
        if (abs(k - i) == abs(col - x[i])) return false; // 同对角线
    }
    return true;
}

void backtrack(int k) {
    if (k > n) {
        count_solutions++;
        // 如果需要输出具体方案，可在这里打印 x[1...n]
        return;
    }

    // 枚举第 k 行皇后可以放的列（1 ~ n）
    for (int col = 1; col <= n; col++) {
        if (check(k, col)) {
            x[k] = col;        // 做选择
            backtrack(k + 1);  // 递归下一行
            // x[k] 无需清空，因为下一轮会被覆盖
        }
    }
}

int main() {
    cin >> n;
    x.assign(n + 1, 0);
    backtrack(1);
    cout << "方案总数: " << count_solutions << endl;
    return 0;
}
```

### 代码优化            
布尔数组打标记法            
把每次冲突判断的复杂度从O(n)降至O(1)，从而将总复杂度降为O(n!)            
```c
int n;
bool col_used[20];
bool diag1[40]; // row + col
bool diag2[40]; // row - col + n
int ans = 0;

void backtrack(int row) {
    if (row > n) { ans++; return; }

    for (int col = 1; col <= n; col++) {
        // 直接查表，O(1)判断
        if (col_used[col] || diag1[row + col] || diag2[row - col + n])
            continue;

        // 打标记（做选择）
        col_used[col] = true;
        diag1[row + col] = true;
        diag2[row - col + n] = true;

        backtrack(row + 1);

        // 回溯撤销标记
        col_used[col] = false;
        diag1[row + col] = false;
        diag2[row - col + n] = false;
    }
}
```

## 复杂度分析            
时间：最坏O(n! * n)，优化后接近O(n!)。实际因为剪枝，远小于n!。
空间：递归深度n，空间O(n)        


# 0-1背包        
## 算法思想
**解空间树**：一棵深度为n的子集树。            
· 左分支：选第i个物品。            
· 右分支：不选第i个物品。        
叶子节点一共有2^n个。            

**剪枝函数**：                
1. 约束函数（左分支）：                
只有当`当前重量 + 当前物品重量 <= 背包容量W`时，才能走左分支。否则直接砍掉该左子树。            
2. 限界函数（右分支）：上界估算            
· 在搜索前把所有物品按性价比降序排序。                    
· 计算上界bound(i)，从第i个物品开始往后，按顺序尽量装，装不下就切开装，得到乐观上界。
· 如果`当前价值cv + bound(i+1) <= 当前全局最优bestV`，则说明哪怕后面拿到极限，也超不过已知最优，直接剪掉右子树。               

## 代码实现            
```c
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

struct Item {
    int w, v;
    double ratio;
};

int n, W;
vector<Item> items;
int bestV = 0; // 全局最优解

// 按性价比降序排列
bool cmp(const Item& a, const Item& b) {
    return a.ratio > b.ratio;
}

// 计算从第 i 个物品起的乐观上界
double bound(int i, int cw, int cv) {
    double total = cv;
    int remW = W - cw;
    while (i < n && items[i].w <= remW) {
        remW -= items[i].w;
        total += items[i].v;
        i++;
    }
    if (i < n) { // 装不下的那个切碎装
        total += (double)remW / items[i].w * items[i].v;
    }
    return total;
}

// 回溯核心
void backtrack(int i, int cw, int cv) {
    if (i == n) {
        bestV = max(bestV, cv);
        return;
    }

    // 左分支：选第 i 个物品（约束：不超重）
    if (cw + items[i].w <= W) {
        backtrack(i + 1, cw + items[i].w, cv + items[i].v);
    }

    // 右分支：不选第 i 个物品（限界：上界 > bestV 才值得走）
    if (bound(i + 1, cw, cv) > bestV) {
        backtrack(i + 1, cw, cv);
    }
}

int main() {
    cin >> n >> W;
    items.resize(n);
    for (int i = 0; i < n; i++) {
        cin >> items[i].w >> items[i].v;
        items[i].ratio = (double)items[i].v / items[i].w;
    }

    sort(items.begin(), items.end(), cmp);
    backtrack(0, 0, 0);

    cout << "最大价值: " << bestV << endl;
    return 0;
}
```

## 复杂度分析                
时间：最坏O(2^n)。通过约束和剪枝，实际往往远小于这个数，在随机数据上可能接近线性或平方级。                
空间：递归栈深度为n，空间O(n)。                
如果n小，W极大，采用回溯法。只受n限制，不随W爆炸；dp会因为W爆内存超时。
n大，W适中，选择动态规划。


# 最大团问题                
## 基础概念                
团：无向图G = (V,E)中，若顶点子集U满足：U中任意两个不同顶点之间都有边相连，则称U为图的一个团。     
最大团即为顶点最多的团。            

## 算法思想            
解空间树：子集树。对每个顶点i，决策只有两种。深度为n，叶子数2^n。                

### 状态变量
· cn：当前团中顶点数（已选个数）            
· bestn：目前找到的最大团顶点数        
· x[i]：当前解向量（是否选顶点i）            
· best[i]：最优解向量               
· 判断新顶点是否能加入团：必须与当前团里所有已选点都有边                    

### 剪枝函数                    
1. 约束函数                
当考虑顶点i时，若它和当前团中所有顶点都相邻，才允许走左分支。                    
2. 限界函数                            
假设当前在子集树第i层，已选`cn`个，剩下`n-i`个顶点还没考虑。                    
上界 = `cn + (n - i)`。                    
如果`cn + (n - i) <= bestn`，说明即使把后面所有点都选上，也超不过已知最大团，直接剪枝右分支。                

## 代码实现        
```c
#include <iostream>
#include <vector>
using namespace std;

int n; // 顶点数
int a[100][100]; // 邻接矩阵，a[i][j]=1 表示有边
int cn = 0;      // 当前团大小
int bestn = 0;   // 当前最优团大小
vector<int> x;   // 当前解
vector<int> bestx; // 最优解

// 检查顶点 i 能否加入当前团（与已选点全相连）
bool canAdd(int i) {
    for (int j = 1; j < i; j++) {
        if (x[j] && !a[i][j]) return false;
    }
    return true;
}

void backtrack(int i) {
    // 到达叶子
    if (i > n) {
        if (cn > bestn) {
            bestn = cn;
            bestx = x;
        }
        return;
    }

    // 左分支：选顶点 i（先检查约束）
    if (canAdd(i)) {
        x[i] = 1;
        cn++;
        backtrack(i + 1);
        cn--;
        x[i] = 0; // 回溯
    }

    // 右分支：不选顶点 i（限界剪枝）
    // 如果 cn + 剩余点数 > bestn 才有必要搜索
    if (cn + (n - i) > bestn) {
        x[i] = 0;
        backtrack(i + 1);
    }
}

int main() {
    n = 5;
    x.assign(n + 1, 0);
    bestx.assign(n + 1, 0);

    // 示例图：5个顶点
    // 边集可自行初始化 a[u][v] = a[v][u] = 1
    // 这里略去手动建边

    backtrack(1);

    cout << "最大团大小: " << bestn << endl;
    cout << "最优解顶点: ";
    for (int i = 1; i <= n; i++) {
        if (bestx[i]) cout << i << " ";
    }
    cout << endl;
    return 0;
}
```

## 复杂度分析            
· 时间：最坏O(2^n * n)。NP完全问题        
· 空间：递归栈深度n，邻接矩阵O(n^2)，总体O(n^2)        

## 优化            
1. 按顶点度降序排序：度数大的先决策，更容易早组成大团，提前更新bestn
2. 分支限界法：用优先队列维护节点的“当前团大小+剩余顶点数”上界，优先扩展上界大的节点，更快找到最优



# 图的m着色问题  
## 问题描述            
给定一个无向连通图G = (V,E)和m种不同的颜色。要求给图中每个顶点涂上一种颜色，使得任意两个相邻的顶点颜色都不同。        
求有多少种不同的着色方案？                

## 解空间结构：m叉树            
共有n个顶点，每个顶点有m种颜色可选。所以解空间是一棵深度为n、每个节点有m个分支的满m叉树。叶子节点总数为m^n。                
用数组x[1...n]表示解，x[i]是顶点i的颜色编号(1-m)。            

## 剪枝函数/约束函数            
当给第`k`个顶点涂颜色`c`时，需要检查它是否与前面已涂色且相邻的顶点颜色冲突。若冲突，跳过。            

## 代码实现            
```c
#include <iostream>
#include <vector>
using namespace std;

int n, m;               // 顶点数、颜色数
int G[100][100];        // 邻接矩阵
vector<int> x;          // 当前颜色方案
int count_solutions = 0; // 合法方案总数

bool check(int k, int c) {
    for (int i = 1; i < k; i++) {
        if (G[k][i] && x[i] == c) return false;
    }
    return true;
}

void backtrack(int k) {
    if (k > n) {
        count_solutions++;
        // 如需输出方案：可在此打印 x[1..n]
        return;
    }

    // 枚举第 k 个顶点的颜色 1~m
    for (int c = 1; c <= m; c++) {
        if (check(k, c)) {
            x[k] = c;
            backtrack(k + 1);
            x[k] = 0; // 回溯恢复（可选，因为下次循环会覆盖）
        }
    }
}

int main() {
    cin >> n >> m;
    // 读入邻接矩阵 G ...
    x.assign(n + 1, 0);
    backtrack(1);
    cout << "着色方案数: " << count_solutions << endl;
    return 0;
}
```

## 复杂度分析            
· 时间复杂度：最坏情况遍历m叉树的所有节点，为O(m^n * n)。如果边很稀疏，接近O(m^n)。                            
· 空间复杂度：递归栈深度n，邻接矩阵O(n^2)，总共O(n^2)            

## 优化        
1. 度数大的先着色，冲突检测更早触发，剪枝更强。            
2. 对称性剪枝：如果题目只要求判定是否存在方案或求色数，对称性剪枝完全正确，即**每次只允许使用当前已用最大颜色编号+1以内的颜色，禁止跳到更大的、还没用过的颜色编号。**               


# 旅行售货员TSP问题         
## 问题描述             
给定`n`个城市以及城市之间的带权完全图。            
一个售货员从某个城市出发，需要访问每个城市恰好一次，最后回到出发城市，找出一条总路程最短的闭合巡回路径。            

## 算法思想            
### 解空间：排列树           
叶子数量为(n-1)!            

### 状态定义            
x[1..n]：当前路径的城市排列，固定x[1] = 1(从1出发)            
cc：当前已经走过的路径长度                    
bestc：当前找到的最短完整回路长度                    
bestx：最优路径排列                    

### 递归过程            
从第2层开始，依次交换x[t]与后面的候选城市，递归到底；到叶子时，加上从最后一个城市回到起点的边权，若比`bestc`小则更新。        

### 剪枝函数                
· 约束函数：当前城市`x[t-1]`到候选城市`x[t]`必须存在边（距离不为无穷大）            
· 限界函数：`cc + 剩余未访问城市的最小出边+回到起点的最小边 >= bestc`则剪枝                

## 代码实现            
```c
#include <iostream>
#include <vector>
#include <algorithm>
#include <climits>
using namespace std;

const int INF = 1e9;
int n;
int G[20][20];   // 邻接矩阵存城市间距离
int x[20];       // 当前路径
int bestx[20];   // 最优路径
int cc = 0;      // 当前路径长度
int bestc = INF; // 当前最优回路长度

// 交换函数（用于回溯中枚举排列）
void swap(int &a, int &b) {
    int t = a; a = b; b = t;
}

// 回溯核心，t 表示当前正在决定路径中第 t 个位置的城市
void backtrack(int t) {
    if (t == n) {
        // 到达叶子：判断最后一个城市能否回到起点1，并更新最优
        if (G[x[n]][1] < INF && cc + G[x[n]][1] < bestc) {
            bestc = cc + G[x[n]][1];
            for (int i = 1; i <= n; i++) bestx[i] = x[i];
        }
        return;
    } else {
        // 枚举第 t 个位置可以放置的城市（排列树：与后面位置交换）
        for (int i = t; i <= n; i++) {
            // 约束：前一个城市到当前候选城市有路
            if (G[x[t - 1]][x[i]] < INF) {
                // 限界：简单下界剪枝（cc + 当前边权 < bestc 才可能更优）
                if (cc + G[x[t - 1]][x[i]] < bestc) {
                    swap(x[t], x[i]);
                    cc += G[x[t - 1]][x[t]];

                    backtrack(t + 1);

                    cc -= G[x[t - 1]][x[t]];
                    swap(x[t], x[i]); // 回溯恢复排列
                }
            }
        }
    }
}

int main() {
    cin >> n;
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= n; j++) {
            cin >> G[i][j];
        }
    }
    // 初始化路径为 1,2,...,n
    for (int i = 1; i <= n; i++) x[i] = i;
    x[1] = 1;

    backtrack(2); // 从第2个位置开始排

    cout << "最短回路长度: " << bestc << endl;
    cout << "最优路径: ";
    for (int i = 1; i <= n; i++) cout << bestx[i] << " ";
    cout << "1" << endl;

    return 0;
}
```

## 复杂度分析                
· 时间：最坏情况O( (n-1)! )                
· 空间：递归栈深度n，路径数相等，共O(n^2)或O(n)                
        
## 优化                 
1. 预计算最小出边下界：对每个城市i，计算他的最小出边`minEdge[i]`。在路径中走到第t层时，下界 = `cc + 剩余城市minEdge之和 + minEdge[x[n]]（回到起点）`。如果这个下界>=bestc，直接剪枝。                    
2. 优先队列分支限界法        
3. 状态压缩DP：dp[mask][i]表示已访问集合为mask、最后在i城市的最短路径。复杂度为O(n^2 * 2^n)，适合`n <= 20`
