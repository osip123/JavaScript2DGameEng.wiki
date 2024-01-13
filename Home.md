Welcome to the JavaScript2DGameEng wiki!

# 1 1)

**The development of the 2D image project will begin in 2023, but the source code was made publicly available only in 2024**

`const canvas = document.getElementById("canvas");
const ctx = canvas.getContext("2d");

import { fpsMeter } from "../script/functionScripts/FPS.js";
import { Player } from "../script/player.js";

const main = () => {
    fpsMeter();
    Player();
}

main()`