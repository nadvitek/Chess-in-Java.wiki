# Castle
Castle is a special move of the king and rook on purpose to hide the king and to get rook in the game.<br>
![](https://github.com/nadvitek/Chess-in-Java/blob/main/wiki_images/castle.png)<br>
Castle can be executed only if these three cases are accomplished:<br>
1. The king nor the rook hasn't moved from the start of the game yet.
2. The king is not in the check and wouldn't be in the check if he would execute the castle.
3. Between the king and the rook isn't any other piece.<br>

These are the cases:<br>
1. In this case, the rook doesn't stand at its starting position so it had to move therefore can't the black player execute the kingside castle<br>
![](https://github.com/nadvitek/Chess-in-Java/blob/main/wiki_images/black_cant_castle.png)<br>
2. In this case the white queen prevents the black king from executing the kingside castle.<br>
![](https://github.com/nadvitek/Chess-in-Java/blob/main/wiki_images/queen_castle.png)<br>
3. In this position the white king can't execute kingside castle, because there is a bishop between him and the rook.<br>
![](https://github.com/nadvitek/Chess-in-Java/blob/main/wiki_images/white_cant_caslte.png)<br>
## Types of the castle
There are two types of castles - kingside and queenside. The kingside castle is executed on the side of the king and the queenside castle is on the side of the queen. When the player executes the kingside castle, the king will move by 2 tiles and so does the rook. When the player executes the queenside castle, the king will move by 2 tiles and the rook by 3 tiles.<br>
<b>The kingside castle of the white player</b><br>
![](https://github.com/nadvitek/Chess-in-Java/blob/main/wiki_images/white_castle.png)<br>
<b>The queenside castle of the white player</b><br>
![](https://github.com/nadvitek/Chess-in-Java/blob/main/wiki_images/white_big_castle.png)<br>
# En passant
It is a special attacking move with a pawn that is possible only if your enemy player moved with his pawn by 2 tiles and the pawn stands now on the same row as one of your pawns and next to him. Now you can execute the en passant (only in this turn) by performing a pawn attacking move and so it will stand behind the attacked pawn. After this move, the attacked pawn will be taken.<br>
![](https://github.com/nadvitek/Chess-in-Java/blob/main/wiki_images/en_passant1.png)<br>
![](https://github.com/nadvitek/Chess-in-Java/blob/main/wiki_images/en_passant2.png)<br>
