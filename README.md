Bonjour, ici on décrit le projet :

Le but : faire une appli avec une couleur pour chaque note.

On fait deux octaves. On part du violet pour les notes graves et on va
jusqu'au jaune pour les notes aigues, en passant par le bleu, le cyan et le
vert. Les couleurs suivent le cercle chromatique.

Octave 0 :
Do, Do#, Ré, Ré#, Mi, Fa, Fa#, Sol, Sol#, La, La#, Si

Octave 1 :
Do, Do#, Ré, Ré#, Mi, Fa, Fa#, Sol, Sol#, La, La#, Si

En Verilog, on peut donner un nombre à chaque note et associer la couleur :

```verilog
module note_couleur(
    input wire [4:0] note,
    output reg [23:0] couleur
);
    always @(*) begin
        case (note)
            5'd0:  couleur = 24'h8000FF; // Do, octave 0
            5'd1:  couleur = 24'h5900FF; // Do#, octave 0
            5'd2:  couleur = 24'h3200FF; // Ré, octave 0
            5'd3:  couleur = 24'h0B00FF; // Ré#, octave 0
            5'd4:  couleur = 24'h001CFF; // Mi, octave 0
            5'd5:  couleur = 24'h0043FF; // Fa, octave 0
            5'd6:  couleur = 24'h0069FF; // Fa#, octave 0
            5'd7:  couleur = 24'h0090FF; // Sol, octave 0
            5'd8:  couleur = 24'h00B7FF; // Sol#, octave 0
            5'd9:  couleur = 24'h00DEFF; // La, octave 0
            5'd10: couleur = 24'h00FFF9; // La#, octave 0
            5'd11: couleur = 24'h00FFD3; // Si, octave 0
            5'd12: couleur = 24'h00FFAC; // Do, octave 1
            5'd13: couleur = 24'h00FF85; // Do#, octave 1
            5'd14: couleur = 24'h00FF5E; // Ré, octave 1
            5'd15: couleur = 24'h00FF37; // Ré#, octave 1
            5'd16: couleur = 24'h00FF11; // Mi, octave 1
            5'd17: couleur = 24'h16FF00; // Fa, octave 1
            5'd18: couleur = 24'h3DFF00; // Fa#, octave 1
            5'd19: couleur = 24'h64FF00; // Sol, octave 1
            5'd20: couleur = 24'h8BFF00; // Sol#, octave 1
            5'd21: couleur = 24'hB1FF00; // La, octave 1
            5'd22: couleur = 24'hD8FF00; // La#, octave 1
            5'd23: couleur = 24'hFFFF00; // Si, octave 1
            default: couleur = 24'h000000;
        endcase
    end
endmodule
```
