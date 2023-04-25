
```
query Pieces {
    pieces {
        id
        piece_code
        name
        category
        updated_at
        created_at    
    }

    piece($p: InputPiece) {
        id
        piece_code
        name
        category
        updated_at
        created_at
    }
}
```