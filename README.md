# s-nft
New project of Blue Chip
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.19;

import "@openzeppelin/contracts/token/ERC721/extensions/ERC721URIStorage.sol";
import "@openzeppelin/contracts/access/Ownable.sol";

/// @title Basit ERC721 NFT örneği (uri depolayan)
contract MyNFT is ERC721URIStorage, Ownable {
    uint256 private _nextTokenId;

    event Minted(address indexed to, uint256 indexed tokenId, string uri);

    constructor(string memory name_, string memory symbol_) ERC721(name_, symbol_) {
        _nextTokenId = 1; // token id 1'den başlasın
    }

    /// @notice Owner'ın herkese veya kendine NFT mint etmesi
    /// @param to NFT'nin gideceği adres
    /// @param tokenURI metadata URI (örn. IPFS cid: ipfs://Qm...)
    function mint(address to, string memory tokenURI) external onlyOwner returns (uint256) {
        uint256 tokenId = _nextTokenId;
        _safeMint(to, tokenId);
        _setTokenURI(tokenId, tokenURI);
        _nextTokenId += 1;

        emit Minted(to, tokenId, tokenURI);
        return tokenId;
    }

    /// @notice Toplam mint edilen token sayısı (basit sayaç)
    function totalMinted() external view returns (uint256) {
        return _nextTokenId - 1;
    }
}
